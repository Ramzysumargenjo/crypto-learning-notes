# Bug Hunting Deep-Dive: Governance Attack / Takeover

**Tanggal:** 2 Des 2026 · **Topik:** §1.13 dari `bug-hunting-basics.md`
**Inti satu kalimat:** Serangan governance tidak membobol kode — ia membeli atau meminjam cukup suara untuk membuat kode yang benar mengeksekusi perintah penyerang, dan ia berhasil saat biaya menguasai suara lebih murah dari nilai treasury yang bisa dipindahkan.

---

## 1. Kenapa kelas ini membunuh di 2024–2026

Tiga serangan dalam 29 bulan terakhir memakai tiga varian berbeda dari kegagalan yang sama:

1. **Suara dibeli di pasar (BonkDAO, Jul 2026):** penyerang belanja $4,4 jt untuk quorum 1% lalu memindahkan ~$20 jt. Tidak ada bug kontrak; setiap transaksi valid.
2. **Suara dicuri lewat teks proposal (Unlock, Des 2026):** proposal berjudul inisiatif AI memindahkan kepemilikan tiga ProxyAdmin ke pengusul. Pemilih membaca judul; kontrak mengeksekusi aksi.
3. **Suara dikuasai whale di turnout rendah (Compound, Jul 2024):** satu grup meloloskan transfer $24 jt dengan 57 alamat yang voting. Dana selamat karena negosiasi, bukan karena mekanisme.

Persamaannya: **keamanan ekonomis governance = biaya menguasai suara penentu**. Kalau angka itu lebih kecil dari nilai yang bisa dieksekusi satu proposal, treasury adalah hadiah, bukan aset yang dijaga. Audit governance karena itu bukan hanya membaca kode Governor — ia menghitung harga serangan dan membandingkannya dengan nilai yang dipertaruhkan.

## 2. Pola kerentanan konkret

### 2.1 Voting power dari saldo saat ini (bisa dipinjam/dibeli sesaat)

```solidity
// RENTAN: suara = saldo token saat vote. Flash loan / beli sesaat = suara penuh.
function castVote(uint256 proposalId, bool support) external {
    uint256 weight = govToken.balanceOf(msg.sender); // bisa dipinjam dalam blok yang sama
    proposals[proposalId].votes += weight;
}

// AMAN: suara dibaca dari snapshot blok sebelum proposal dibuat (OpenZeppelin GovernorVotes).
// Token yang dibeli/dipinjam setelah snapshot tidak menambah suara untuk proposal ini.
function _getVotes(address account, uint256 timepoint, bytes memory) internal view override returns (uint256) {
    return govToken.getPastVotes(account, timepoint); // timepoint = snapshot proposal
}
```

**Uji:** di fork, flash-loan token governance, buat proposal, vote, eksekusi — semua dalam satu transaksi. Kalau berhasil, temuan Critical. Pola klasiknya Beanstalk (2022, $182 jt); varian belinya BonkDAO (§4.2).

### 2.2 Timelock tanpa peran pembatalan (proposal jahat tidak bisa dihentikan)

```solidity
// RENTAN: timelock hanya menunda. Begitu proposal antre, tidak ada jalur batal on-chain.
contract Timelock {
    function queue(bytes32 id) external { eta[id] = block.timestamp + DELAY; }
    function execute(bytes32 id) external { require(block.timestamp >= eta[id]); _run(id); }
    // tidak ada cancel()
}

// AMAN: TimelockController OpenZeppelin dengan CANCELLER_ROLE dipegang guardian multisig.
// Proposal yang terdeteksi jahat selama masa tunda bisa dibatalkan sebelum eksekusi.
timelock.grantRole(timelock.CANCELLER_ROLE(), guardianMultisig);
```

**Uji:** antrekan proposal transfer treasury ke alamat uji, lalu coba batalkan dengan setiap peran yang ada. Kalau tidak ada peran yang bisa membatalkan, masa tunda hanya memberi penyerang jadwal pasti — persis kegagalan Unlock (§4.1), di mana tim tahu dua hari sebelumnya dan tetap tidak bisa menghentikan eksekusi.

### 2.3 Aksi proposal tidak terikat teksnya (judul AI, aksi transfer kepemilikan)

```solidity
// RENTAN: proposal = (targets, calldatas) bebas. UI menampilkan deskripsi pengusul;
// pemilih tidak pernah melihat bahwa calldata memanggil transferOwnership(attacker).
function propose(address[] calldata targets, bytes[] calldata calldatas, string calldata description) external;

// AMAN (lapis-lapis):
// 1) Dekode & tampilkan setiap aksi (target, selector, argumen) di UI voting — bukan hanya deskripsi.
// 2) Allowlist selector untuk aksi treasury rutin; transfer kepemilikan/upgrade butuh jalur khusus.
// 3) Simulasi proposal di fork sebelum voting dibuka; hasil simulasi (delta saldo, perubahan owner) dipublikasikan.
```

**Uji:** buat proposal dengan deskripsi jinak dan calldata `transferOwnership(attacker)` ke ProxyAdmin. Kalau halaman voting tidak menandai aksi itu secara eksplisit, jalur penipuan teks terbuka.

### 2.4 Quorum lebih murah dari treasury (kegagalan ekonomis, bukan kode)

```solidity
// RENTAN SECARA EKONOMIS: quorum 1% supply, treasury $20 jt, biaya beli 1% = $4,4 jt.
// Penyerang untung ~4,5x bahkan setelah menjual kembali token suaranya.
// AMAN: quorum & proposal threshold diskalakan terhadap nilai yang bisa dieksekusi:
// - quorumFraction cukup tinggi sehingga biaya serangan > nilai maksimum satu proposal
// - cap nilai per proposal (transfer treasury besar wajib beberapa proposal / supermajority)
// - voting delay + periode cukup panjang agar pemegang pasif sempat bereaksi
```

**Uji (hitung, jangan menebak):** biaya serangan = harga token × suara yang dibutuhkan untuk quorum+mayoritas pada turnout realistis (bukan 100%). Bandingkan dengan nilai maksimum yang bisa dipindahkan satu proposal. Rasio < 1 = Critical ekonomis, walau semua kode "benar".

### 2.5 Vote snipe di menit terakhir (suara penentu masuk sebelum tutup)

Unlock melaporkan suara penentu masuk dua menit sebelum voting ditutup. Tanpa mekanisme perpanjangan, pemilih lain tidak punya waktu bereaksi.

```solidity
// AMAN: OpenZeppelin GovernorPreventLateQuorum — kalau quorum baru tercapai
// di akhir periode, voting diperpanjang otomatis (mis. 2 hari) agar ada waktu melawan.
```

**Uji:** simulasikan vote besar pada blok terakhir periode. Periode harus memanjang; kalau proposal langsung bisa diantrekan, snipe terbuka.

## 3. Checklist audit governance

- [ ] Voting power dibaca dari snapshot blok sebelum proposal (`getPastVotes`), bukan saldo saat vote?
- [ ] Delegasi: token yang baru didelegasikan setelah snapshot tidak menambah suara proposal berjalan?
- [ ] Proposal threshold: berapa biaya token untuk membuat proposal? Lebih murah dari nilai yang bisa dieksekusi?
- [ ] Quorum: hitung biaya serangan pada turnout realistis (cek turnout historis proposal sebelumnya). Biaya serangan > nilai maksimum satu proposal?
- [ ] Timelock: ada delay eksekusi? Ada `CANCELLER_ROLE` yang benar-benar dipegang guardian/multisig aktif — dan pernah diuji?
- [ ] Aksi proposal: setiap (target, selector, argumen) terdekode dan tampil ke pemilih? Ada allowlist/cap untuk transfer treasury dan perubahan kepemilikan?
- [ ] `transferOwnership` / `upgradeTo` / perubahan ProxyAdmin lewat governance biasa, atau jalur khusus dengan supermajority + delay lebih panjang?
- [ ] Late-quorum protection aktif (perpanjangan otomatis saat quorum tercapai di akhir)?
- [ ] Voting delay antara proposal dibuat dan voting dibuka cukup untuk membaca aksi (bukan hanya judul)?
- [ ] Treasury: satu proposal bisa menguras seluruh treasury, atau ada cap per proposal / per periode?
- [ ] Siapa memegang suara terbesar hari ini (cek distribusi delegasi on-chain)? Satu entitas > quorum sendiri = sentralisasi kritis.
- [ ] Jalur darurat: kalau proposal jahat lolos, apa yang bisa dilakukan dalam masa tunda — batalkan, pause, atau hanya peringatan off-chain?
- [ ] Proposal historis: pernah ada proposal yang aksinya tidak cocok dengan deskripsinya? Pernah ada snipe menit terakhir?

**Bukti wajib di fork:** (1) flash-loan/beli suara → proposal transfer → eksekusi; (2) proposal jahat terantre → coba batalkan dengan semua peran; (3) snipe blok terakhir → cek perpanjangan. Tanpa tiga demonstrasi ini, temuan governance hanya klaim.

## 4. Contoh hack nyata 2024–2026

### 4.1 Unlock DAO — 1 Des 2026, Base (~$18.100 + tarikan user berlanjut)
Proposal "AI Integration & Automation Initiative" diajukan 19 Nov; voting tutup 29 Nov dengan 12,79 jt UP setuju (60,8%) melawan 8,25 jt. Tiga aksinya memindahkan kepemilikan ProxyAdmin token UP, timelock, dan governor ke wallet pengusul. Tim memperingatkan 29–30 Nov dan meminta ~130 wallet me-revoke approval ke 64 Lock, tetapi **timelock tidak punya cancellation role** — proposal yang sudah antre tidak bisa ditarik on-chain. Eksekusi 1 Des 02:28 UTC; ~$18.100 keluar dari treasury dalam hitungan menit, lalu ~1.095 USDC ditarik dari empat wallet lewat Lock yang di-upgrade penyerang.
**Akar masalah:** aksi tidak terikat teks (§2.3) + timelock tanpa pembatalan (§2.2) + suara penentu masuk dua menit sebelum tutup (§2.5). Tiga lapis pertahanan gagal sekaligus; nilai kerugian kecil hanya karena treasury Base-nya kecil.

### 4.2 BonkDAO — 6 Jul 2026, Solana (~$20 jt)
Proposal BIP #76 (30 Jun) berjanji reward untuk pemilih YES; instruksi tersembunyinya memindahkan 4,43 triliun BONK ke wallet penyerang. Quorum hanya 1% supply (~879,95 miliar BONK). Penyerang belanja ~$4,4 jt di Bybit/Binance pada 4–5 Jul, menguasai 99,9% suara setuju di antara tujuh alamat yang voting (turnout 2,9% dari 18.000+ anggota), lolos quorum dengan margin <0,3%. **Tanpa timelock**, proposal tereksekusi seketika; ~$20 jt berpindah, ~$188 ribu ke exchange dalam sembilan jam, sisanya ke multisig penyerang.
**Akar masalah:** quorum lebih murah dari treasury (§2.4: $4,4 jt membeli $20 jt) + eksekusi tanpa delay (§2.2) + turnout rendah. Kode governance bekerja persis seperti tertulis — desain ekonomisnya yang gagal.

### 4.3 Compound Proposal 289 — 28 Jul 2024, Ethereum ($24 jt diarahkan, $0 hilang)
Whale "Humpy" dan grup Golden Boys meloloskan Proposal 289 dengan 682.191 suara melawan 633.636 — hanya 57 alamat voting — mengarahkan 499.000 COMP (~$24 jt) ke vault goldCOMP yang dikontrol multisig grup itu sendiri, yang bisa menarik dana tanpa persetujuan DAO. Proposal dibatalkan beberapa hari kemudian setelah negosiasi produk staking; tidak ada dana hilang.
**Akar masalah:** turnout rendah + tidak ada veto/guardian pembatalan yang efektif (§2.2, §2.4). Yang menyelamatkan Compound adalah negosiasi off-chain, bukan mekanisme — pertahanan yang sama tidak tersedia untuk Unlock dua tahun kemudian.

## 5. Pelajaran lintas kasus

1. **Hitung harga serangan, bukan hanya baca kode.** BonkDAO dan Compound lolos semua pemeriksaan kode; keduanya gagal aritmetika quorum-vs-treasury.
2. **Timelock tanpa cancel adalah jadwal, bukan pertahanan.** Unlock membuktikan masa tunda tanpa peran pembatalan hanya memberi penyerang waktu eksekusi yang pasti.
3. **Pemilih membaca judul; kontrak mengeksekusi calldata.** Dekode aksi dan simulasi fork adalah bagian dari keamanan, bukan fitur UI.
4. **Turnout adalah parameter keamanan.** Quorum yang aman pada turnout 30% bisa fatal pada turnout 3%. Pakai turnout historis terendah, bukan rata-rata, saat menghitung biaya serangan.

## Sumber
- Unchained (1 Des 2026) — Unlock: eksekusi 02:28 UTC, tiga ProxyAdmin, ~$18.100, vote 12,8 jt vs 8,2 jt: https://unchainedcrypto.com/unlock-dao-hit-in-malicious-governance-attack-18100-withdrawn-so-far/
- AirdropAlert (1 Des 2026) — Unlock: suara penentu dua menit sebelum tutup, tarikan 1.095 USDC: https://airdropalert.com/blogs/unlock-protocol-hack/
- Halborn (Jul 2026) — BonkDAO: proposal 30 Jun, $4,4 jt beli suara, 99,878% suara, tanpa timelock: https://www.halborn.com/blog/post/explained-the-bonkdao-hack-july-2026
- BlockSec (Jul 2026) — BonkDAO: quorum 879,95 miliar, tujuh alamat voting, akar masalah ekonomis: https://blocksec.com/blog/defi-security-incidents-afx-trade-ostium
- CryptoCoinBeat (25 Nov 2026) — Compound Proposal 289: 682.191 vs 633.636, ~$24 jt, dibatalkan setelah negosiasi: https://cryptocoinbeat.com/ratings/defi-protocols/compound-protocol
- Don't Get Rekt — katalog governance takeover, pola snapshot vs saldo saat ini: https://dontgetrekt.today/dev/governance-attack
