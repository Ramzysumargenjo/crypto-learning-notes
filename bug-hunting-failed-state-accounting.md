# Deep-Dive: Failed-State & Partial-Fill Accounting — Saat Transaksi Gagal Tetap Menulis State

**Tanggal:** 21 Des 2026 · **Konteks:** lanjutan rencana 4 minggu di `bug-hunting-basics.md` (setelah itu: spesialisasi). Topik sebelumnya: restaking/slashing (20 Des), prediction market (19 Des), ZK verifier (18 Des). Kelas ini belum ada deep-dive-nya: business-logic membahas akuntansi jalur sukses, async-order membahas timing eksekusi vs batal di perps — tapi belum ada yang membedah **jalur gagal itu sendiri**: reject, rollback, cancel, refund, partial fill, dan write-off. Di jalur-jalur itulah state paling sering tertinggal tidak konsisten, karena developer menguji jalur sukses 100x dan jalur gagal sekali.

**Kenapa sekarang:** EVAA (TON, 19 Des 2026, ~$1,21 jt) terkonfirmasi tim: deposit yang ditolak pool tetap hidup di sub-account dan jadi collateral ~2,2 jt tsTON dari modal ~$90. Seminggu sebelumnya Drift v1 (17 Des, $540 rb) membayar refund tanpa menghapus entitlement. Dua minggu sebelumnya Omnipair (14 Des, $176 rb) menulis bad debt langsung ke reserve penentu harga. Polanya sama: **operasi yang gagal/sebagian mengubah satu catatan tapi tidak catatan pasangannya**, dan selisihnya bisa diuangkan.

## 1. Model mental: setiap operasi punya dua catatan

Setiap deposit/withdraw/claim/order menulis minimal dua hal: **aset riil** (saldo token, reserve, vault) dan **catatan hak** (collateral tercatat, entitlement, allowance, saldo internal, share). Jalur sukses menjaga keduanya sinkron. Jalur gagal punya empat cara merusaknya:

| Pola | Yang terjadi | Contoh |
|---|---|---|
| Reject tanpa rollback | Lapisan atas mencatat, lapisan bawah menolak, lapisan atas tidak diberi tahu | EVAA |
| Refund tanpa pencabutan hak | Aset dikembalikan, allowance/entitlement yang dibuat tetap hidup | Hedgey, Drift v1 |
| Partial settlement | Sebagian batch/order di-settle, sebagian cuma diakui salah satu lapisan | Aztec Connect |
| Kredit tanpa transfer | Catatan hak ditulis dari deklarasi pesan, aset riil tidak pernah berpindah | Allbridge CCTP |
| Write-off ke state harga | Kerugian parsial dibukukan ke reserve yang juga menentukan harga | Omnipair |

Invarian yang selalu diuji, di semua jalur termasuk gagal:

```
catatan hak user  ≤  aset riil yang mendukungnya
setelah cancel/refund/reject: hak = 0 dan aset kembali, ATAU hak utuh dan aset tetap — tidak pernah campuran
```

Campuran adalah uangnya. Deposit kembali + allowance hidup = Hedgey. Refund dibayar + entitlement hidup = Drift. Deposit ditolak + collateral tercatat = EVAA.

## 2. Pola kerentanan konkret

### 2.1 Reject di lapisan bawah, catatan di lapisan atas tidak dibatalkan (EVAA)

Arsitektur dua lapis (sub-account ↔ pool, router ↔ vault, L2 ↔ L1) berbahaya saat lapisan bawah bisa menolak update **tanpa revert transaksi keseluruhan** — misalnya mengembalikan exit code / status enum alih-alih revert. Lapisan atas yang tidak memeriksa status itu melanjutkan seolah sukses.

```solidity
// RENTAN: pool menolak (return code), sub-account tetap mencatat.
function deposit(uint256 amount) external {
    collateral[msg.sender] += amount;              // catatan ditulis dulu
    int256 rc = pool.updateDeposit(msg.sender, amount);
    // rc diabaikan: kalau pool menolak (total jadi negatif, cap penuh),
    // collateral di atas tetap hidup tanpa backing.
}

// AMAN: status wajib diperiksa; penolakan = revert / rollback catatan.
function deposit(uint256 amount) external {
    int256 rc = pool.updateDeposit(msg.sender, amount);
    require(rc == 0, "pool rejected");
    collateral[msg.sender] += amount;              // catat hanya setelah diterima
}
```

Varian EVAA persisnya lebih halus: rollback deposit/withdraw yang gagal menciptakan utang tsTON palsu di sub-account; pool menolak update yang membuat total tercatat negatif (exit code 5) tapi sub-account tidak diberi tahu dan tetap menyimpan deposit yang tidak pernah tercatat pool. Withdraw berikutnya mengurangi deposit hantu itu, saldo tercatat pool jatuh ke ~nol, model bunga tanpa cap utilisasi menggelembungkan rate. ~390 ronde mengubah 100 tsTON (~$90) jadi ~2,2 jt tsTON collateral, lalu pinjam 796.299 USDT + 494.071 TON. Dua bug berpasangan: reject tak terpropagasi **dan** rate tanpa cap. Satu saja tidak cukup; audit wajib mencari pasangannya.

Cek audit: cari semua pemanggilan antar-kontrak yang mengembalikan status/exit code/bool dan tidak diperiksa. Di EVM bentuknya `call` tanpa cek `success`, token yang return `false` alih-alih revert, dan `try/catch` yang menelan kegagalan tapi state sebelum `try` sudah tertulis.

### 2.2 Cancel/refund mengembalikan aset tapi tidak haknya (Hedgey, Drift v1)

Jalur batal wajib membalikkan **semua** efek jalur buat: aset, allowance, entitlement, nonce, lock. Yang paling sering tertinggal adalah hak yang tidak terlihat sebagai saldo: ERC-20 allowance, approval, entitlement claim, saldo internal.

```solidity
// RENTAN (Hedgey): create memberi allowance ke locker pilihan caller,
// cancel me-refund deposit tapi allowance tidak dicabut.
function createLockedCampaign(address tokenLocker, uint256 amount) external {
    token.safeTransferFrom(msg.sender, address(this), amount);
    token.safeIncreaseAllowance(tokenLocker, amount); // hak dibuat
}
function cancelCampaign(uint256 id) external {
    token.safeTransfer(campaigns[id].creator, campaigns[id].amount); // aset kembali
    // allowance ke tokenLocker tetap hidup -> transferFrom dana orang lain
}

// AMAN: cancel membalikkan keduanya, locker divalidasi milik protokol.
function cancelCampaign(uint256 id) external {
    Campaign storage c = campaigns[id];
    token.safeDecreaseAllowance(c.tokenLocker, c.amount); // hak dicabut dulu
    token.safeTransfer(c.creator, c.amount);
    delete campaigns[id];
}
```

Drift v1 bentuk entitlement-nya: claim refund membayar USDC tapi tidak men-clear trading balance di belakangnya. Saldo hantu $10 dipindah antar-akun lewat ~1.000 order expire, di-claim lagi, diulang ~54.000 kali sampai vault refund $540.258,53 tersisa $162,10. Program v1 sudah tutup sejak Mei 2022 tapi tidak pernah dimatikan dan upgrade authority-nya none — **jalur refund warisan yang tidak ada yang mengawasi adalah permukaan serangan permanen**. Fix-nya satu baris (debit entitlement saat claim); yang mahal adalah tidak ada yang membaca kode mati itu selama 4 tahun.

Cek audit: untuk setiap `create/open/deposit`, daftar semua hak yang dibuat; untuk setiap `cancel/refund/close/expire`, buktikan satu per satu hak itu dicabut. Tabel pasangan ini adalah deliverable auditnya.

### 2.3 Partial settlement: dua lapisan beda cakupan (Aztec Connect)

Batch settlement berbahaya saat lapisan pembukti dan lapisan pembayar memproses **jumlah baris berbeda**. Aztec: ZK proof memverifikasi batch dalam chunk tetap 32 baris dan mengkredit saldo L2, tapi settlement L1 hanya memproses `numRealTxs` baris pertama yang dideklarasikan submitter. Deposit di baris index 1 dengan `numRealTxs=1`: saldo L2 terkredit, cek deposit L1 (signature + kurangi pending balance) tidak pernah jalan. ~$2,19 jt dalam satu tx, 14 rollup berantai; proof system dinyatakan tidak jebol — bug-nya di kontrak Solidity yang percaya deklarasi cakupan.

```solidity
// RENTAN: submitter mendeklarasikan berapa baris yang "riil",
// proof mengkredit semuanya, L1 hanya menagih sebagian.
function processRollup(bytes calldata proof, uint256 numRealTxs) external {
    verifier.verify(proof);                        // kredit 32 baris
    for (uint256 i = 0; i < numRealTxs; i++) {     // tagih numRealTxs baris
        collectDeposit(txs[i]);
    }
}

// AMAN: cakupan diturunkan dari data terverifikasi, bukan deklarasi;
// baris di luar cakupan wajib terbukti kosong di dalam proof.
function processRollup(bytes calldata proof, Tx[32] calldata txs) external {
    verifier.verify(proof, txs);                   // proof mengikat isi batch
    for (uint256 i = 0; i < 32; i++) {
        if (txs[i].isDeposit) collectDeposit(txs[i]); // semua baris deposit ditagih
    }
}
```

Generalisasi: kapan pun ada parameter `count`/`numReal`/`filledAmount` dari caller yang menentukan berapa banyak yang di-settle, tanyakan siapa yang mengkredit sisanya. Partial fill di DEX/perps bentuknya sama: order terisi sebagian, fee/margin/refund dihitung dari jumlah penuh (atau sebaliknya).

### 2.4 Kredit dari deklarasi pesan, bukan dari delta saldo (Allbridge CCTP)

Jalur "deposit diterima" yang menulis kredit dari byte pesan — tanpa membuktikan aset berpindah — mengkredit uang hantu. Allbridge: `receiveCctpMessage()` menulis `receivedMessages[messageHash] = amount - fee` dari offset pesan ter-attestasi Circle, tanpa cek USDC benar-benar ter-mint/saldo berubah dan tanpa validasi sender/recipient TokenMessenger. Attestasi membuktikan pesan disubmit, bukan nilai berpindah. Pesan generik 1.000.000 USDC tanpa burn, flash loan menambal saldo agar payout 999.000 lolos, net ~$189.752 terkuras.

```solidity
// RENTAN: kredit dari deklarasi.
function receiveMessage(bytes calldata message) external {
    uint256 amount = parseAmount(message);
    credit[parseRecipient(message)] += amount;    // aset belum tentu ada
}

// AMAN: kredit dari delta saldo terukur + validasi pengirim resmi.
function receiveMessage(bytes calldata message) external {
    require(parseSender(message) == remoteTokenMessenger, "sender");
    uint256 before = usdc.balanceOf(address(this));
    transmitter.receiveMessage(message);           // mint riil terjadi di sini
    uint256 received = usdc.balanceOf(address(this)) - before;
    credit[parseRecipient(message)] += received;   // hanya yang benar-benar masuk
}
```

Aturan umumnya sudah dikenal dari token-integration (fee-on-transfer), tapi di sini kegagalannya bukan token nakal — transfernya **nol** dan tetap dikredit. Delta saldo adalah satu-satunya bukti; deklarasi, event, dan attestasi bukan.

### 2.5 Write-off parsial mengubah state harga (Omnipair)

Saat satu pool dipakai bersama untuk lending dan AMM, jalur gagal-bayar menyentuh harga. Omnipair: likuidasi menyisakan shortfall, write-off bad debt mengurangkan utang tak tertagih langsung dari reserve token yang dipinjam dan menambah collateral sitaan ke reserve sebelah — reserve yang sama menentukan spot price constant-product. Penyerang borrow lalu melikuidasi dirinya di 27 pool, harga terdistorsi sampai dilaporkan 16,8× di satu pool, swap melawan harga rusak di tx yang sama. Total $176.330.

```solidity
// RENTAN: bad debt dibukukan ke reserve penentu harga.
function writeOffBadDebt(uint256 shortfall) internal {
    reserveBorrowed -= shortfall;                  // harga spot ikut berubah
}

// AMAN: bad debt dibukukan ke akun kerugian terpisah / insurance fund;
// reserve AMM hanya berubah lewat swap dan likuiditas riil.
function writeOffBadDebt(uint256 shortfall) internal {
    insuranceFund -= shortfall;                    // harga tidak tersentuh
    badDebtTotal += shortfall;
}
```

Cek audit: petakan semua penulis reserve/rate/index. Penulis yang bukan swap/deposit riil (write-off, rebalance, fee accrual, donasi) adalah calon manipulasi harga gratis.

## 3. Checklist audit jalur gagal

Untuk setiap fungsi yang bisa gagal, batal, refund, expire, atau terisi sebagian:

- [ ] **Peta pasangan:** daftar semua catatan yang ditulis jalur sukses (aset, collateral, entitlement, allowance, share, nonce, lock). Jalur gagal membalikkan semuanya? Buktikan satu per satu, bukan "kelihatannya".
- [ ] **Status penolakan:** pemanggilan antar-kontrak mengembalikan exit code/bool/status? Diperiksa di semua pemanggil? `try/catch` menelan kegagalan setelah state tertulis?
- [ ] **Urutan catat-vs-transfer:** catatan hak ditulis sebelum atau sesudah aset benar-benar berpindah/diterima lapisan bawah? Kredit dari delta saldo terukur atau dari deklarasi parameter/pesan?
- [ ] **Cakupan batch:** parameter count/numReal/filled dari caller menentukan settlement? Lapisan lain mengkredit lebih banyak dari yang ditagih? Baris di luar cakupan terbukti kosong?
- [ ] **Partial fill:** fee, margin, refund, dan sisa order dihitung dari jumlah terisi atau jumlah awal? Sisa yang tidak terisi kembali ke siapa, kapan, dan bisa di-claim dua kali?
- [ ] **Rate/index tanpa cap:** exchange rate, borrow rate, atau index bisa melonjak saat saldo tercatat mendekati nol (pembagi kecil)? Ada cap utilisasi/rate per blok?
- [ ] **Kode mati yang masih hidup:** program/kontrak versi lama, vault refund warisan, jalur migrasi — masih bisa dipanggil? Siapa mengawasi saldonya? Upgrade authority none = bug di dalamnya permanen.
- [ ] **Loop amplifikasi:** selisih kecil per ronde (deposit $90, saldo $10) bisa diulang ribuan kali dalam satu/antar tx? Biaya per ronde vs hasil per ronde?
- [ ] **Pasangan bug:** reject tak terpropagasi + rate tanpa cap (EVAA); refund tanpa debit + akun baru bebas dibuat (Drift). Satu bug jalur gagal biasanya butuh pasangan untuk jadi uang — cari pasangannya.
- [ ] **PoC wajib jalur gagal:** test yang memaksa reject/cancel/partial di tengah operasi dan menegaskan invarian `hak ≤ aset pendukung` sesudahnya. Fuzz dengan handler yang mengacak sukses/gagal per langkah, bukan cuma urutan sukses.

## 4. Contoh hack nyata 2024–2026

| Kasus | Tanggal | Kerugian | Akar masalah | Status |
|---|---|---|---|---|
| Hedgey Finance | 19 Apr 2024 | ~$2,7 jt riil (notional $44,7 jt, mayoritas token BONUS likuiditas tipis) | Cancel refund deposit, allowance ke locker pilihan caller tidak dicabut; loop create→cancel flash loan, `transferFrom` dana kampanye orang lain | Terkonfirmasi post-mortem Hedgey |
| Aztec Connect | 14 Jun 2026 | ~$2,19 jt (+$88 rb serangan kedua 15 Jun) | Proof kredit batch 32 baris, settlement L1 hanya tagih `numRealTxs` baris deklarasi submitter; deposit tak tertagih jadi saldo tanpa backing | Terkonfirmasi resmi Aztec Labs |
| Allbridge (CCTP) | redeem 19 Agu 2026 | net ~$189.752 (deklarasi pesan 1 jt USDC) | Kredit dari byte pesan ter-attestasi tanpa cek mint/delta saldo dan tanpa validasi sender/recipient; pesan tanpa burn | Analisis pihak ketiga (SlowMist); post-mortem resmi tidak ditemukan |
| Omnipair V1 | 14 Des 2026 | $176.330 | Write-off bad debt dikurangkan dari reserve AMM penentu harga; self-liquidation 27 pool distorsi harga s.d. 16,8×, swap di tx sama | Terkonfirmasi post-mortem Omnipair 17 Des |
| Drift v1 refund vault | 17 Des 2026 | $540.096 | Claim refund bayar USDC tanpa clear entitlement; saldo hantu $10 diputar ~54.000x; program tutup 2022 tak pernah dimatikan | Disclosure pihak ketiga + saldo vault teramati on-chain; pernyataan resmi belum ada saat laporan terbit |
| EVAA (TON) | 19 Des 2026 | ~$1,21 jt | Rollback gagal → utang palsu sub-account; pool tolak update tanpa memberi tahu; ~390 ronde; rate tanpa cap gelembungkan $90 → ~2,2 jt tsTON collateral | Terkonfirmasi tim; terlewat audit Quantstamp + Trail of Bits |

Adjacent (rounding parsial, kelas tetangga): Balancer V2 3 Nov 2025 ~$121,1 jt (exact-out membulatkan input ke bawah, diulang ~65x satu batchSwap) dan Bunni 2 Sep 2025 ~$8,4 jt (44 withdraw kecil membulatkan idle balance turun tanpa burn shares sebanding) — keduanya terkonfirmasi post-mortem tim, dibahas di deep-dive arithmetic/vault.

Catatan label: Panoptic V2 18 Des 2026 (351.024 USDC teramati) **tidak** masuk tabel sebagai contoh kelas ini — teori fee estimated-vs-actual masih pihak ketiga, root cause resmi belum terbit. Jangan pakai kasus belum terkonfirmasi sebagai bukti pola.

## 5. Pelajaran buat hunting

1. **Uji jalur gagal seperti jalur sukses.** Setiap `cancel/refund/expire/reject/partial` adalah fungsi akuntansi penuh. Kalau test suite protokol hanya menguji happy path, di situlah bug-nya menunggu.
2. **Selisih kecil × loop besar = exploit.** $90 dan $10 adalah modal EVAA dan Drift. Nilai temuan dari hasil per ronde × ronde maksimum, bukan dari satu ronde.
3. **Kode mati memegang uang hidup.** Vault refund 2022, program v1, jalur migrasi: inventarisasi semua kontrak lama yang masih memegang saldo dan masih bisa dipanggil. Tidak ada yang mengauditnya karena "sudah tutup".
4. **Dua lapisan = dua kebenaran.** Sub-account vs pool, L2 vs L1, pesan vs saldo: setiap batas lapisan wajib punya rekonsiliasi yang revert saat tidak cocok, bukan status yang boleh diabaikan.
5. **Audit punya tanggal kedaluwarsa, jalur gagal tidak.** EVAA upgrade 7 Des, exploit 19 Des, dua audit terlewat. Diff pasca-audit dan jalur reject adalah dua permukaan pertama yang dicek di target baru.

## Sumber

- EVAA terkonfirmasi tim, rollback gagal + exit code 5 + ~390 ronde: https://dev.to/pandasecurity/evaa-exploit-failed-rollback-inflates-tston-collateral-13cp
- Hedgey allowance tidak dicabut saat cancel: https://guardian.security/blog/hedgey-finance-exploit-explained/ · https://www.stateward.com/vulnerabilities/WEB3-HEDGEY-2024
- Aztec Connect partial settlement, post-mortem resmi: https://www.aztec-labs.com/blog/aztec-connect-incident.html · https://blockaid.io/blog/219m-drained-on-aztec-how-blockaid-flagged-an-exploit-before-it-happened
- Allbridge CCTP kredit tanpa mint (analisis SlowMist): https://alphaday.com/security/exploits/allbridgecctp-exploit-analysis
- Omnipair write-off bad debt ke reserve, post-mortem resmi 17 Des 2026: https://stalkchain.com/news/omnipair-v1-exploit-165k-solana-26-pools · https://medium.com/@kunwarsiddarths/when-bad-debt-becomes-a-price-lever-inside-the-176k-omnipair-v1-self-liquidation-exploit-1d2fda1e27ef
- Drift v1 refund tanpa debit entitlement (disclosure pihak ketiga): https://anceta.com/research/drift-v1-refund-vault-540k-traced · https://cryptobulletin.info/drift-v1-refund-vault-drained-540k-dec-19/
- Balancer V2 rounding post-mortem: https://guardian.security/blog/balancer-exploit-post-mortem/
- Bunni rounding: https://www.quadrigainitiative.com/hackfraudscam/bunniroundingvulnerabilityenablescomplexflashloanattack.php
- Panoptic status belum terkonfirmasi: https://seedcrypt.app/blog/panoptic-v2-exploit-404500-usdc-fee-accounting-two-wallets
