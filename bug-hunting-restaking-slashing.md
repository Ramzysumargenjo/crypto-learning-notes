# Deep-Dive: Restaking & Slashing — Saat Fitur Keamanan Adalah Jalur Pencuriannya

**Tanggal:** 20 Des 2026 · **Konteks:** lanjutan rencana 4 minggu di `bug-hunting-basics.md` (setelah itu: spesialisasi). Topik sebelumnya: prediction market/resolusi optimistik (19 Des), ZK verifier/circuit (18 Des), VM auth impersonation (17 Des). Kelas ini belum ada deep-dive-nya: governance membahas voting, MPC membahas quorum signer, proxy membahas upgrade — tapi belum ada yang membedah restaking, di mana **kontrak yang mengambil dana user bukan bug, melainkan fitur yang didokumentasikan**, dan pertanyaan auditnya adalah siapa yang bisa memicu fitur itu, atas aturan siapa, dan apakah user bisa keluar sebelum kena.

**Kenapa sekarang:** 2026 membuktikan tiga hal sekaligus. EigenYields memakai redistributable slashing untuk memindahkan dana delegator ke vault-nya sendiri (29 Mar 2026, angka sengketa $74–250 jt). Seorang operator mendirikan AVS sendiri, mengalokasikan stETH sendiri, men-slash 90,5%-nya, dan menerima 31,1 stETH ke wallet sendiri (29 Okt–5 Nov 2026) — tidak ada dana user hilang, tapi transaksinya tidak bisa dibedakan dari exploit dan ether.fi mem-pause 10 kontrak 51 menit. Dan ether.fi membuang restaking dari weETH (6 Agu 2026), EigenCloud TVL jatuh dari puncak $22,06 Miliar (Agu 2025) ke kisaran $3,3–5,1 Miliar (Des 2026, beda snapshot). Restaking menyusut bukan karena hack besar, tapi karena pasar akhirnya menghargai risikonya. Auditor yang paham kelas ini bisa menilai LRT/AVS dalam hitungan menit; yang tidak, akan membaca halaman yield dan berhenti.

## 1. Model mental: dua lapis aturan, satu tumpukan ETH

Staking biasa: ETH di-slash hanya atas daftar pelanggaran konsensus Beacon Chain yang pendek, publik, dan sama untuk semua validator (proxy Chaos Labs ~0,04%/tahun untuk slashing operasional). Restaking menumpuk lapis kedua: **setiap AVS (actively validated service) menulis aturan penaltinya sendiri**, operator memilih ikut Operator Set mana, dan mengalokasikan Unique Stake (irisan stake per set, total ≤100% sejak upgrade EigenLayer 17 Apr 2025). EigenLayer core hanya menegakkan cap dan akuntansi; **apakah slash sah diputuskan kontrak AVS itu sendiri** — boleh ada timelock/challenge/fraud proof, boleh juga tidak ada sama sekali.

Persamaan keamanan inti yang harus selalu diuji:

```
yield ekstra tahunan  >>  probabilitas slash × fraksi stake yang hilang
```

Contoh terukur dari literatur: alokasi 3/3/2/2 ETH ke set A/B/C/unallocated, satu fault signer memicu slash 50% A + 100% B = hilang 4,5/10 ETH (45%), sementara yield ekstra 15–20 bp/tahun butuh 225–300 tahun untuk menutupnya. Unique Stake mencegah ETH yang sama di-slash dua kali; ia **tidak** mencegah satu fault operator (kunci/infra/client yang sama) memicu banyak set sekaligus. Korelasi, bukan double-counting, adalah risikonya.

Tiga jendela waktu yang mengunci user:

| Jendela | Durasi (EigenLayer, per Des 2026) | Sifat |
|---|---|---|
| Deallocation delay | 14 hari | Stake yang sudah ditarik alokasinya tetap slashable |
| Withdrawal queue | 7 hari | Slashable, tidak menghasilkan yield |
| Slasher-change delay (ELIP-013, Jan 2026) | 17,5 hari | Ganti konfigurasi slasher — **tidak** mencakup ganti implementasi di balik proxy slasher yang sama |
| Resolution delay (Core v1.13.0, Jun 2026) | 7 hari | Sebelum share ter-slash benar-benar dibakar/diredistribusi |

Redistributable slashing (sejak Jul 2025, ELIP-006): dana ter-slash tidak dibakar tapi dikirim ke recipient yang ditetapkan saat set dibuat. EigenLayer sendiri mengakui ini menaikkan insentif untuk men-slash. Di sinilah slashing berubah dari penalti menjadi jalur transfer nilai — dan permukaan auditnya berubah total.

## 2. Pola kerentanan konkret

### 2.1 Operator mendirikan AVS sendiri (self-AVS theft)

Dokumentasi EigenLayer sendiri blak-blakan: operator yang kompromi bisa mendirikan AVS sendiri untuk mencuri dana user. Delegasi bersifat all-or-nothing ke satu operator dan stake berikutnya auto-delegate ke operator yang sama; operator memilih set dan alokasi. User tidak menyetujui AVS satu per satu.

```solidity
// RENTAN: operator bebas mengalokasikan stake delegator ke set mana pun,
// termasuk set yang slasher + recipient-nya dia sendiri.
function allocate(address operatorSet, uint256 bps) external onlyOperator {
    allocations[msg.sender][operatorSet] = bps; // langsung efektif / delay pendek
}

// AMAN (pola yang dicari auditor): alokasi baru efektif setelah delay
// yang lebih panjang dari waktu exit delegator, recipient redistribusi
// tidak boleh operator/afiliasinya, dan set baru wajib opt-in delegator
// untuk redistributable set.
function allocate(address operatorSet, uint256 bps) external onlyOperator {
    require(!isRedistributable(operatorSet) || delegatorOptIn[msg.sender][operatorSet]);
    pendingAllocations[msg.sender][operatorSet] =
        Pending(bps, block.timestamp + ALLOCATION_DELAY); // >= deallocation + withdrawal
}
```

Yang diaudit: apakah allocation delay ≥ waktu yang dibutuhkan delegator untuk benar-benar keluar (deallocation 14 hari + withdrawal 7 hari)? Kalau alokasi efektif lebih cepat daripada exit, delay itu dekorasi.

### 2.2 Slasher proxy mengosongkan timelock

ELIP-013 memberi 17,5 hari sebelum perubahan konfigurasi slashing berlaku — tapi reviewer Sigma Prime (Kirk Baird) menunjuk lubangnya: slasher berupa proxy bisa mengganti implementasi tanpa mengganti alamat slasher, jadi delay tidak pernah terpicu. Council mencatatnya sebagai item dokumentasi non-blocking.

```solidity
// RENTAN: alamat slasher tetap, logika di baliknya bisa diganti kapan pun.
contract SlasherProxy {
    address public impl; // diganti admin tanpa timelock
    fallback() external { /* delegatecall ke impl */ }
}

// AMAN: implementasi dipin / upgrade slasher wajib timelock yang sama
// dengan slasher-change delay + event publik berisi diff hash.
function upgradeSlasher(address newImpl) external onlyTimelock {
    require(block.timestamp >= upgradeEta); // eta = umumkan + 17.5 hari
    emit SlasherUpgraded(impl, newImpl, codehash(newImpl));
    impl = newImpl;
}
```

Cek audit: untuk setiap slasher, baca `extcodehash` + slot implementasi ERC-1967. Slasher upgradeable tanpa timelock = aturan penalti bisa ditulis ulang sepihak; nilai temuan ini sebagai blast radius penuh alokasi set, bukan "centralization risk" generik.

### 2.3 Redistribusi ke pihak yang memutuskan slash

Burn = penalti murni, tidak ada yang untung dari slash yang salah. Redistribusi = ada penerima. Kalau penerima, slasher, dan operator berafiliasi (atau satu entitas), setiap slash adalah transfer ke diri sendiri dengan label penalti.

```solidity
// RENTAN: recipient == AVS itu sendiri, trigger subjektif, tanpa challenge.
function slash(address operator, uint256 amount) external onlySlasher {
    _burnShares(operator, amount);
    token.transfer(avsVault, amount); // AVS menilai, AVS menerima
}

// AMAN: trigger objektif terverifikasi on-chain (equivocation proof),
// challenge window sebelum redistribusi, recipient independen dari slasher.
function slash(address operator, bytes calldata proof) external {
    require(verifyEquivocation(proof), "no objective fault");
    pendingSlash[operator] = Pending(amount, block.timestamp + CHALLENGE_WINDOW);
}
```

### 2.4 Trigger subjektif / off-chain

Bandingkan dua AVS nyata: mev-commit (Primev) — trigger sempit (propose dari builder non-partisipan), penalti tetap 1 ETH/slot, insurance fund 100 ETH, nol event slashable ~15 bulan testnet+mainnet per review Mar 2025. ETHGas/Vision AVS — penalti proporsional, enforcement saat ini **off-chain di ledger internal**, on-chain slashing direncanakan belum live. "Slashable" yang ditegakkan ledger internal tidak bisa diaudit; ia adalah janji akuntansi. Babylon sebaliknya: EOTS membuat equivocation membocorkan private key secara matematis, self-enforcing tanpa komite — tapi angka penaltinya sendiri sengketa antar-sumber (cap 0,1% vs seluruh delegasi), dan equivocation tidak sengaja dari infra duplikat memicu kriptografi yang sama dengan yang jahat.

Aturan audit: trigger harus (a) objektif dan bisa diverifikasi pihak ketiga dari data publik, (b) penaltinya tetap/tercap, bukan persentase tak terbatas, (c) ditegakkan on-chain. Gagal satu = harga risikonya naik kelas.

### 2.5 LRT pooling menyembunyikan eksposur

Holder eETH/ezETH/pufETH/rsETH tidak memilih operator/AVS; issuer memilih untuk semua depositor sekaligus. Satu slash operator memukul semua LRT yang mendelegasikan ke operator itu bersamaan. Konsentrasi nyata: Vision AVS live 12 Feb 2025 mengamankan 2,78 jt ETH, 1,3 jt di antaranya dari ether.fi — hampir separuh keamanan satu AVS dari satu issuer. Sisi sebaliknya juga benar: issuer bisa melindungi holder dengan tidak opt-in (ether.fi harus opt-in terpisah sebelum slashing AVS bisa menyentuh eETH; akhirnya restaking dibuang total dari weETH Agu 2026).

Ditambah lapis wrapper: kerugian LRT terbesar 2026 bukan slashing — Kelp rsETH ~$292–293 jt (Apr 2026) lewat jalur bridge/cross-chain token-nya. Audit LRT = slashing + kontrak wrapper + bridge + exit queue (antrean exit validator Ethereum pernah ~9,22 hari Mei 2026; ether.fi pernah memproses 542.792 ETH = 19,6% TVL dalam 33 hari, median claimable 4,9 hari). Diskon LRT di bawah NAV bukan uang gratis kalau antreannya berminggu-minggu.

### 2.6 Exit yang tetap terekspos (slashable-while-leaving)

Stake dalam deallocation (14 hari) dan withdrawal queue (7 hari) tetap slashable dan tidak menghasilkan yield. Serangan/kejadian di jendela ini memukul user yang sudah memutuskan pergi. Varian evasion sebaliknya juga ada di literatur audit (Sigma Prime): performance deposit yang hanya dicek saat deposit membuka jalur menghindari slashing. Dua arah sama-sama diaudit: bisakah operator menghindari penalti yang sah, dan bisakah user yang keluar tetap kena penalti yang tidak ia setujui?

## 3. Checklist audit restaking / LRT / AVS

- [ ] **Peta alokasi live:** Operator Set + AVS apa saja yang menempel pada stake ini HARI INI (bukan saat launch), berapa % per set, berapa % redistributable?
- [ ] **Siapa slasher-nya:** satu slasher per set (ELIP-013)? Alamatnya proxy? Implementasi bisa diganti siapa, timelock berapa, event publik?
- [ ] **Trigger:** objektif terverifikasi on-chain (equivocation, builder non-partisipan) atau subjektif/off-chain ledger? Ada challenge window/fraud proof?
- [ ] **Penalti:** tetap per kejadian atau % alokasi? Cap tertulis? Kalau tidak ada cap publik, asumsikan 100% alokasi.
- [ ] **Recipient redistribusi:** dibakar atau dikirim? Ke siapa, afiliasi dengan operator/slasher/AVS?
- [ ] **Delay vs exit:** allocation delay ≥ deallocation (14 hari) + withdrawal (7 hari)? Delegator bisa keluar penuh sebelum alokasi baru efektif?
- [ ] **Korelasi operator:** satu operator menjalankan berapa set dengan kunci/infra/client yang sama? Diversifikasi operator antar-set?
- [ ] **Konsentrasi issuer:** berapa % keamanan AVS berasal dari satu LRT/issuer? Berapa % pool LRT di satu operator?
- [ ] **Lapis wrapper:** kontrak LRT, bridge, share accounting (flash-loan skimmable?), beacon state-root oracle, alamat withdrawal vault.
- [ ] **Exit nyata:** antrean exit minggu ini berapa lama, median claimable historis, diskon pasar vs NAV lebih lebar dari LST pembanding?
- [ ] **Rasio:** yield ekstra (bp/tahun) vs worst-case loss (% principal). Tulis angkanya; bp melawan puluhan persen = tolak kecuali trigger sangat sempit.
- [ ] **Dokumen vs kontrak:** docs masih menyebut auto-restaking padahal sudah dibuang? (Terjadi nyata 2026.) Verifikasi dari kontrak/alokasi on-chain, bukan halaman marketing.

## 4. Contoh nyata 2024–2026

### 4.1 EigenYields — redistributable slashing sebagai jalur ambil dana (29 Mar 2026)

Delegator menyetor 1,5 ETH via Lido ke strategi stETH EigenLayer (Okt 2025), mendelegasikan ke "Yield AVS" EigenYields. 29 Mar 2026 AVS itu memakai redistributable slashing memindahkan dana delegator ke "vaults"-nya sendiri; UI menunjukkan 1,5199 stETH withdrawable, withdrawal selesai mengembalikan **1 wei**. Situs EigenYields memasang banner "YOUR FUNDS ARE SAFE" dan menyebutnya strategi yield; receipt token dijanjikan redeemable 24–48 jam, delegator lain mengaku tidak bisa klaim pada tanggal yang dijanjikan. Total sengketa: poster forum ~$250 jt, analis on-chain menghitung ~$74 jt dari 10 transaksi `SlashExecuted`; keduanya dari user, bukan EigenLayer; satu-satunya kata semi-resmi adalah support agent mengutip tiket "EigenYields used the slashing mechanism to reallocate"; tidak ada postmortem ditemukan; apakah Operator Set-nya terotorisasi dengan benar masih pertanyaan terbuka. **Akar masalah:** fitur bekerja seperti dirancang — AVS menulis logika slashing sendiri, operator meng-opt-in delegator, recipient adalah AVS sendiri. Yang gagal bukan kode, tapi tiga gerbang yang tidak ada: opt-in delegator per redistributable set, independensi recipient, dan trigger objektif. Angka pastinya TIDAK DIKETAHUI; mekanismenya yang jadi pelajaran.

### 4.2 Self-AVS operator — bentuk exploit tanpa korban (29 Okt–5 Nov 2026)

Operator men-deploy AVS 29 Okt, mengalokasikan stETH-nya sendiri, men-slash ~90,5% stake itu 10 menit kemudian; 5 Nov AVS melepas 31,1 stETH ke wallet operator sendiri. Tidak ada dana user bergerak dan EigenLayer mengonfirmasi slash itu disengaja — tapi monitoring ether.fi membacanya sebagai kemungkinan exploit dan mem-pause 10 kontrak selama 51 menit. **Akar masalah:** di level transaksi, self-slash yang sah dan pencurian delegator via AVS sendiri **identik**. Deteksi tidak bisa membedakan niat; satu-satunya pembeda adalah apakah stake yang di-slash milik operator sendiri atau delegator. Ini bukti mainnet bahwa jalur §2.1 bukan teori — tinggal ganti sumber stake-nya.

### 4.3 Kelp rsETH — kerugian terbesar bukan slashing (Apr 2026) + ether.fi keluar (Agu 2026)

Kelp DAO rsETH kehilangan ~$292–293 jt lewat jalur cross-chain/wrapper token-nya, bukan base-layer slashing. Holder kehilangan uang dengan cara yang sama, tapi ceknya beda total: bridge dan kontrak LRT, bukan aturan AVS. Empat bulan kemudian ether.fi menghapus seluruh eksposur restaking dari weETH (6 Agu 2026; restaking pindah ke weETHs di Symbiotic, ~$18 jt ≈ 0,5% basis staking vs 1,72 jt weETH beredar; aset ter-restake <1% dari ~separuh di awal 2026). EigenCloud TVL: puncak $22,06 Miliar Agu 2025 → $3,3–5,1 Miliar Des 2026 (beda snapshot/metode, jangan kutip satu angka sebagai pasti); Symbiotic ~$343 jt dari puncak $2,70 Miliar Des 2024. **Akar masalah:** yield 2024 adalah points/airdrop subsidy; saat subsidy berhenti, revenue fee layanan nyata tidak menutup risiko slashing+exit+wrapper yang ditumpuk. Sektor ini tidak diretas sampai mati — ia dihargai ulang sampai kecil. Untuk bug hunter: target menyusut, tapi yang tersisa (AVS dengan fee nyata: bridge, oracle, underwriting) adalah yang layak diaudit serius.

## 5. Implikasi praktis untuk hunting

1. **Temuan restaking yang dibayar adalah jalur spesifik**, bukan "AVS bisa men-slash" generik: slasher proxy tanpa timelock, allocation delay lebih pendek dari exit, recipient berafiliasi, trigger off-chain, opt-in delegator yang hilang. Tulis blast radius terukur (alokasi set × % yang bisa diambil) seperti temuan MPC/quorum.
2. **Baca pasangan delay.** 17,5 hari slasher-change tidak berarti apa-apa di samping proxy yang bisa ganti impl dalam satu tx. Selalu cek slot implementasi slasher.
3. **Redistributable = kelas risiko berbeda.** Set yang membakar dan set yang mengirim ke vault AVS tidak boleh dinilai dengan checklist yang sama; yang kedua adalah transfer nilai berlabel penalti.
4. **Jangan percaya halaman yield/docs.** Verifikasi alokasi, operator, dan status restaking dari on-chain; docs terbukti basi berbulan-bulan di siklus ini.
5. **Scope dulu tetap berlaku:** banyak AVS/LRT di Immunefi/Cantina dengan fee/KYC bervariasi — cek scope-fee-gate sebelum audit, dan pastikan kelas temuan (centralization/slashing-design) masuk scope bayaran program itu, bukan cuma bug kode.

## Sumber (diakses 20 Des 2026)

- AltCodex 16 Des 2026 — mekanisme slashing, Unique Stake, ELIP-013 + lubang proxy Sigma Prime, EigenYields 29 Mar 2026 ($74–250 jt sengketa), Kelp ~$292 jt, tabel platform: https://altcodex.com/what-slashing-means-for-restaked-eth/
- RootCrak 18 Nov 2026 — self-AVS operator 29 Okt–5 Nov 2026 (90,5%, 31,1 stETH, pause ether.fi 51 menit), ether.fi buang restaking weETH 6 Agu 2026, TVL sektor, exit queue 9,22 hari: https://rootcrak.com/blog/restaking-slashing-risk-2026.html
