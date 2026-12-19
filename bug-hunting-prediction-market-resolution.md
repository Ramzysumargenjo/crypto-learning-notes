# Deep-Dive: Prediction Market & Resolusi Oracle Optimistik — Saat "Kebenaran" Diputuskan Bond dan Voting

**Tanggal:** 19 Des 2026 · **Konteks:** lanjutan rencana 4 minggu di `bug-hunting-basics.md` (setelah itu: spesialisasi). Topik sebelumnya: ZK verifier/circuit (18 Des), VM/runtime auth impersonation (17 Des). Kelas ini belum ada deep-dive-nya: oracle/flashloan membahas harga yang dimanipulasi dalam satu transaksi, governance membahas voting protokol — tapi belum ada yang membedah pasar prediksi, di mana **hasil akhir bukan angka dari feed, melainkan kalimat bahasa manusia yang ditafsirkan proposer, disputer, dan pemilih token**.

**Kenapa sekarang:** Insiden terbesar prediction market 2024–2026 bukan drain kontrak klasik. Tidak ditemukan contoh terverifikasi di periode ini di mana bug split/merge Polymarket menguras collateral secara langsung. Yang terbukti berulang justru lebih mahal: pasar ratusan juta dolar diputuskan oleh pertanyaan ambigu + voting UMA terkonsentrasi, dan — di lapisan settlement — order yang "terisi" off-chain ternyata bisa dibatalkan sebelum settle on-chain (ghost fills, riset 2026). Jadi audit prediction market = audit tiga permukaan sekaligus: **semantik pertanyaan, ekonomi dispute, dan akuntansi token kondisional**. Melewatkan satu = melewatkan bug-nya.

## 1. Model mental: tiga mesin yang harus sepakat

Arsitektur gaya Polymarket/UMA terdiri dari tiga mesin terpisah:

1. **Conditional Token Framework (CTF, Gnosis).** Satu *condition* = `(oracle, questionId, outcomeSlotCount)`, `conditionId = keccak256(oracle, questionId, outcomeSlotCount)`. Collateral di-split: `1 USDC → 1 YES + 1 NO`; merge adalah kebalikannya; setelah resolusi, `reportPayouts([1,0])` atau `[0,1]` membuat token pemenang redeem 1:1 dan yang kalah 0. Token posisi adalah ERC-1155.
2. **Optimistic oracle (UMA OO/MOOV2).** Proposer mengajukan jawaban + bond (dilaporkan umumnya ratusan dolar per pasar — angka yang beredar $500–$750, **bervariasi per request, verifikasi on-chain, jangan asumsikan konstan**). Liveness/challenge window ~2 jam: tidak ada dispute → jawaban diterima. Ada dispute → bond lawan dipasang; di Polymarket dispute pertama me-reset pertanyaan ke ronde proposal baru, dispute berikutnya naik ke Data Verification Mechanism (DVM): voting token UMA ter-stake, pemenang dispute mengambil bond-nya kembali + separuh bond pihak kalah. Jawaban DVM bisa juga "too early" (proposer salah karena peristiwa belum selesai) atau "unknown" → pasar settle 50-50, tiap share redeem $0,50.
3. **Order book off-chain, settlement on-chain (CLOB).** Matching cepat di server, eksekusi final di kontrak exchange Polygon. Order adalah pesan bertanda tangan; prasyarat on-chain-nya (saldo, allowance, nonce) **masih bisa diubah maker setelah match**.

Kegagalan bisa lahir di sambungan antar-mesin: pertanyaan yang dibaca manusia ≠ `questionId`/ancillary data yang diikat kontrak; jawaban oracle benar tapi dilaporkan ke condition yang salah; match off-chain benar tapi settlement on-chain revert. Dan kegagalan paling khas: **semua mesin bekerja persis seperti dirancang, tapi desain ekonominya membuat jawaban salah menjadi jawaban yang menguntungkan**.

Persamaan keamanan inti yang harus selalu diuji auditor:

```
biaya memalsukan resolusi  >  keuntungan maksimum dari posisi di pasar itu
```

Biaya memalsukan = bond yang hangus + biaya membeli/menyewa suara DVM + slashing yang benar-benar diterapkan. Keuntungan = ukuran posisi × selisih harga. Kalau pasar bernilai $237 jt diadili token oracle bermarket-cap ~$100 jt (kasus Zelenskyy di bawah), persamaan itu sudah kalah sebelum kode dibaca.

## 2. Pola kerentanan konkret

### 2.1 Pertanyaan ambigu = bug spesifikasi yang tidak bisa di-patch

Oracle optimistik tidak menjawab "apa yang terjadi", ia menjawab "apa bunyi aturan resolusi". Kata tak terdefinisi ("suit", "agree to a deal", "sell") menjadi permukaan serangan: pihak yang kalah secara fakta bisa menang secara tafsir, dan clarifikasi yang diterbitkan **setelah** trading berjalan mengubah kontrak ekonomi yang sudah dibeli trader.

Yang diaudit bukan cuma kontrak, tapi teks pasar:

- Istilah kunci tidak didefinisikan operasional (siapa sumber resmi? ambang bukti apa? foto/media/konsensus?).
- Zona waktu & batas inklusif/eksklusif tidak eksplisit ("before April", "by May 31" — kejadian vs *konfirmasi* kejadian di dalam jendela?).
- Peristiwa bisa terjadi sebagian / diumumkan tapi belum efektif / dibatalkan setelahnya — tidak ada cabang aturan.
- Clarification bisa diterbitkan sepihak di tengah jalan tanpa membatalkan/men-settle ulang pasar.
- Tidak ada cabang "unknown/50-50" yang jelas, atau sebaliknya 50-50 bisa dipicu pihak yang posisinya kalah (lihat §2.3).

Ini bukan "risiko non-teknis". Di bug bounty, temuan kelas ini hanya dibayar bila program memasukkan resolusi pasar dalam scope — cek scope dulu (pelajaran tetap: scope sebelum audit). Tapi untuk menilai keamanan protokol, teks pertanyaan adalah bagian dari trusted computing base.

### 2.2 Ekonomi bond: dispute yang tidak rasional secara individu

Bond tetap (ratusan dolar) melawan pasar jutaan dolar menciptakan asimetri:

- **Proposer jahat/terburu-buru** mempertaruhkan bond kecil; bila tidak ada yang dispute dalam ~2 jam (pasar sepi, jam tidur, UI dispute bermasalah), jawaban salah menjadi final. Liveness pendek = keamanan bergantung pada *siapa yang sedang online*, bukan pada bond.
- **Disputer** harus memasang bond lawan + menanggung risiko DVM memihak mayoritas. Voting DVM memberi hadiah pada yang sejalan dengan hasil akhir dan menghukum yang menyimpang — insentifnya adalah **menebak suara mayoritas**, bukan menyatakan fakta. Bila whale terlihat condong ke satu sisi, pemilih kecil rasional ikut condong, dan hasil mengunci dirinya sendiri (Schelling point yang salah).
- **Konsentrasi suara**: bila dua whale menguasai >50% suara ter-stake, "desentralisasi" DVM adalah fiksi; biaya menyerang = biaya mengoordinasikan/menyewa segelintir alamat, bukan membeli mayoritas token di pasar terbuka. Pemilih yang juga memegang posisi besar di pasar yang diadili adalah konflik kepentingan struktural — tidak ada recusal di voting token anonim.
- **Bond tidak diskalakan ke open interest.** Pasar $7 jt dan pasar $700 memakai bond yang sama; rasio bond/nilai-pasar runtuh tepat di pasar yang paling layak diserang.

Mitigasi yang benar-benar mengubah persamaan: bond & liveness diskalakan ke ukuran pasar, liveness lebih panjang untuk pasar besar/ambigu, quorum + ambang supermajority DVM yang dihitung dari stake aktif (bukan token beredar), slashing yang material, dan — yang dilakukan UMA sejak Agu–Sep 2025 lewat UMIP-189/ManagedOptimisticOracleV2 — whitelist proposer berakurasi terbukti untuk proposal pertama (dispute tetap permissionless). Whitelist mengurangi proposal ceroboh, tapi **tidak** memperbaiki konsentrasi DVM; jangan jual itu sebagai fix manipulasi.

### 2.3 Memicu "unknown"/50-50 dan "too early" sebagai strategi

Dua jawaban non-biner adalah vektor profit tersendiri:

- Posisi yang hampir pasti kalah (harga ~0,02) menjadi bernilai $0,50 bila pasar dipaksa resolve unknown. Mengaburkan pertanyaan, menyerang sumber resolusi, atau memicu dispute beruntun sampai DVM menyerah bisa bernilai 25× lipat. Audit: siapa yang bisa mengusulkan/memaksa jalur unknown, dan apakah biayanya < keuntungan posisi kalah?
- Proposal "too early" yang disengaja bisa mengunci pasar, menunda payout, dan menggerakkan harga di pasar terkait (mis. pasar "sebelum tanggal X" vs "sebelum tanggal Y") sambil proposer hanya kehilangan bond kecil. Delay adalah produk yang bisa dijual ke posisi lain.

### 2.4 Callback oracle tidak diautentikasi / tidak diikat ke pertanyaan

Kelas bug kontrak paling klasik di adapter resolusi: siapa pun bisa memanggil fungsi penyelesaian, atau jawaban untuk satu pertanyaan dipakai menyelesaikan pertanyaan lain.

```solidity
// RENTAN: tidak ada cek pengirim, tidak ada ikatan questionId->condition
function resolve(bytes32 conditionId, uint256[] calldata payouts) external {
    ctf.reportPayouts(questionOf[conditionId], payouts); // siapa pun, payout apa pun
}

// AMAN: hanya oracle/adapter resmi, payout divalidasi, satu kali, terikat hash pertanyaan
function resolve(bytes32 questionId, uint256[] calldata payouts) external {
    require(msg.sender == umaAdapter, "not oracle");
    bytes32 conditionId = conditionOf[questionId];
    require(conditionId != bytes32(0) && !resolved[conditionId], "unknown/done");
    require(payouts.length == 2, "slots");
    // hanya [1,0], [0,1], atau [1,1] (50-50) yang sah untuk biner
    require(
        (payouts[0] == 1 && payouts[1] == 0) ||
        (payouts[0] == 0 && payouts[1] == 1) ||
        (payouts[0] == 1 && payouts[1] == 1), "bad payout vector");
    resolved[conditionId] = true;               // effects sebelum interactions
    ctf.reportPayouts(questionId, payouts);
}
```

Varian halus: `questionId` diturunkan dari ancillary data (teks pertanyaan + aturan) — bila adapter menerima ancillary data dari pemanggil tanpa mencocokkan hash yang terdaftar saat pasar dibuat, penyerang mengajukan pertanyaan *mirip* dengan aturan yang menguntungkannya dan memakai jawabannya untuk condition korban. Selalu: `require(keccak256(ancillaryData) == registeredHash[conditionId])`.

Juga periksa: oracle yang terdaftar di `prepareCondition` adalah adapter yang dimaksud (bukan EOA operator yang bisa resolve sepihak), dan tidak ada fungsi admin `emergencyResolve` tanpa timelock/multisig yang diam-diam mengalahkan seluruh mekanisme dispute.

### 2.5 Akuntansi CTF: split/merge/redeem dan matching di atas $1

Invariant yang tidak boleh pecah: `YES + NO = 1 collateral`, selalu, di semua jalur (split, merge, redeem, convert, matching engine).

```solidity
// RENTAN (matching engine): YES dibeli 0,60 dan NO dibeli 0,45.
// Terkumpul 1,05 per pasangan, tapi split hanya mencetak pasangan senilai 1,00
// -> insolven 0,05/pasangan, ditambal dari collateral pengguna lain.
function matchMint(Order calldata yes, Order calldata no) internal {
    require(yes.price + no.price >= 1e18, "under"); // arah cek terbalik!
    // ...
}

// AMAN: pasangan mint tidak boleh menagih lebih dari 1; selisih di bawah 1
// adalah price improvement yang WAJIB dibagikan eksplisit, bukan disimpan diam-diam.
function matchMint(Order calldata yes, Order calldata no) internal {
    uint256 total = yes.price + no.price;
    require(total <= 1e18, "over $1: cannot mint");
    // distribusi surplus (1 - total) ke kedua pihak sesuai aturan tertulis,
    // bukan ke operator; catat fee terpisah dan eksplisit.
}
```

Pola terkait dari audit nyata (Phage Security, ringkasan pola audit prediction market):

- **Reentrancy ERC-1155.** Token posisi punya receive hook (`onERC1155Received`). Fungsi yang mengirim token sebelum memperbarui state (saldo internal, status redeem, accounting convert) bisa dimasuki ulang. `nonReentrant` di semua fungsi yang mengeluarkan token/collateral, atau transfer paling akhir setelah semua state final (CEI).
- **Partition tidak divalidasi.** `splitPosition` menerima `partition` (indexSet). Partition yang tumpang tindih, kosong, atau tidak menutupi semua outcome bisa mencetak token yang redeem-nya melebihi collateral bila wrapper tidak memvalidasi — jangan percaya input partition dari pemanggil; turunkan dari condition terdaftar.
- **Collateral salah/fee-on-transfer/rebasing.** Split mengasumsikan 1 token masuk = 1 token tercatat. Collateral ber-fee atau rebasing membuat pool kurang dari kewajiban redeem (kelas token-integration/yield-rebasing yang sudah ada deep-dive-nya — di sini dampaknya: pemenang terakhir tidak bisa redeem penuh).
- **Redeem berulang / indexSet ganda.** `redeemPositions` dengan indexSet duplikat atau redeem setelah merge harus nol; uji bahwa total payout semua pemegang ≤ collateral terkunci, termasuk jalur 50-50.
- **Rounding.** Harga dalam tick, payout dibagi `sum(payouts)`: pembulatan harus selalu menguntungkan pool (bukan pemanggil), dan dust tidak boleh bisa dipanen berulang lewat split/redeem mikro.

### 2.6 Neg-risk: satu adapter menjadi oracle untuk semua kaki

Pasar multi-outcome (mis. 36 kandidat) di Polymarket bukan satu condition 36-slot, melainkan banyak condition biner yang diikat `NegRiskAdapter`: adapter adalah oracle tercatat untuk tiap kaki, dan `convertPositions` menukar sekumpulan token NO menjadi token YES kaki tersisa + collateral, 1:1, tanpa menunggu resolusi — karena tepat satu outcome menang.

Permukaan auditnya:

- **Invariant tepat-satu-pemenang.** Bila dua kaki bisa resolve YES (bug adapter, pertanyaan tumpang tindih, kandidat mundur/diganti), convert + redeem membayar > collateral. Bila semua kaki resolve NO, pemegang YES tidak dapat apa-apa dan collateral terkunci. Adapter harus memaksa: satu YES ⇒ semua kaki lain NO, secara atomik.
- **Convert accounting.** Konversi NO-set → YES + collateral harus persis: jumlah kaki, indexSet yang dikecualikan, dan `amount` divalidasi terhadap `negRiskMarketId` yang benar. IndexSet yang salah/kaki dari pasar lain yang tercampur = mencetak YES gratis. Uji fuzz: untuk semua subset, nilai convert = nilai redeem di semua skenario pemenang.
- **Sentralisasi berpindah, bukan hilang.** Adapter adalah titik tunggal: kompromi/upgrade adapter = kompromi semua pasar neg-risk sekaligus. Cek siapa bisa upgrade, timelock, dan apakah `reportPayouts` per kaki hanya bisa dipicu jawaban UMA untuk pertanyaan kaki itu (bukan satu jawaban dipakai untuk semua).
- **Kandidat berubah di tengah jalan** (mundur, meninggal, diskualifikasi): aturan pasar + adapter harus sepakat kaki mana yang menang/kalah; ketidaksepakatan teks vs kode adalah bug resolusi §2.1 versi multi-outcome.

### 2.7 Timing settlement: ghost fills dan jendela match→settle

Matching off-chain + settlement on-chain membuka jendela TOCTOU: order valid saat di-match, lalu maker membatalkan prasyaratnya sebelum transaksi settle mendarat — revoke allowance, memindahkan saldo, bump nonce, atau memanfaatkan proxy/wallet trap. Hasilnya "ghost fill": taker mengira terisi (harga di UI sudah bergerak), settlement revert, dan maker lolos dari trade yang sudah tidak menguntungkan setelah berita/harga bergerak. Ini opsi gratis (free option) untuk maker yang cepat.

Audit/uji: apakah exchange mengunci dana/allowance saat order ditempatkan (escrow) atau hanya mengecek saat settle; berapa lama jendela match→settle dalam praktik; apakah order punya expiry dan nonce per-order yang tidak bisa di-bump massal; siapa menanggung gas revert; apakah operator mensubsidi gas sehingga serangan massal membakar operator. Riset 2026 mengukur skala ini di Polymarket (lihat §3) dan menemukan kelas yang sama di tiga pasar lain yang diuji — ini pola industri, bukan bug satu platform.

Timing lain yang wajib dicek:

- **Trading setelah peristiwa diketahui tapi sebelum resolusi** (latency arbitrage terhadap proposer): pasar belum ditutup padahal hasil sudah pasti di dunia nyata; siapa yang bisa menutup pasar dan seberapa cepat.
- **Proposal sebelum peristiwa selesai** ("too early") yang lolos karena liveness habis sebelum ada yang sadar — terutama pasar yang berakhir di jam sepi/zona waktu lain.
- **Dispute window vs kemacetan chain**: liveness 2 jam di atas kertas bisa menyusut efektif bila gas melonjak/reorg; disputer kecil tersingkir oleh biaya gas + bond.
- **Redeem sebelum finalitas DVM**: payout tidak boleh cair dari proposal yang masih bisa di-dispute; cek tidak ada jalur `redeem` yang membaca jawaban optimistik yang belum final.

## 3. Contoh nyata 2024–2026

Catatan kejujuran: **tidak ada drain kontrak prediction market besar yang terverifikasi pada periode ini** dalam sumber yang dicek. Tiga kasus di bawah adalah kegagalan resolusi/settlement terverifikasi — dana berpindah ke pihak yang "salah" menurut fakta/aturan awal, yang bagi korban sama saja dengan hack, tapi akar masalahnya ekonomi/semantik, bukan bug Solidity. Bedakan itu dalam laporan.

1. **"Ukraine agrees to Trump mineral deal before April?" — Mar 2025, volume >$7 jt.** Aturan pasar mensyaratkan konfirmasi resmi pemerintah AS/Ukraina; tanpa kesepakatan resmi, pasar tetap resolve **Yes** pada 25 Mar 2025. Analisis on-chain yang dilaporkan media: satu whale UMA memakai tiga akun dengan total ~5 jt token ≈ 25% suara. Polymarket menyebutnya situasi "unprecedented", menyatakan bukan kegagalan pasar, dan **tidak memberi refund**. Akar masalah: §2.2 persis — suara DVM terkonsentrasi + pemilih berpotensi berkepentingan, bond dispute ratusan dolar melawan pasar jutaan. (Sumber: AInvest, DeFi Planet, Mar 2025.)
2. **"Will Zelenskyy wear a suit before July?" — Jun–Jul 2025, volume ~$237 jt.** Pasar tidak pernah mendefinisikan "suit". Zelenskyy tampil di KTT NATO 24 Jun dengan jaket hitam + celana senada yang disebut "suit" oleh banyak media; UMA tetap memfinalkan **No** awal Jul (alasan: konsensus pelaporan kredibel tidak terbukti), dengan suara No ~93% di dua ronde dispute menurut studi kasus voting. Market cap UMA saat itu dilaporkan ~$100 jt — **lebih kecil dari pasar yang diadilinya**, sehingga persamaan biaya-serang vs keuntungan (§1) secara struktural tidak terpenuhi. UMA menyatakan tidak ada bukti manipulasi; yang terbukti adalah ambiguitas + konsentrasi + insentif ikut-mayoritas. Respons sesudahnya: UMIP-189/ManagedOptimisticOracleV2 (whitelist proposer, Agu–Sep 2025) — mengurangi proposal ceroboh, tidak menyelesaikan konsentrasi DVM. (Sumber: Decrypt & CoinDesk, 9 Jul 2025.)
3. **Ghost fills — riset 2025–2026 atas settlement Polymarket.** Dua paper arXiv (2026) merekonstruksi jutaan transaksi match-order yang revert (1,8–2,0 jt tx dalam jendela studi ~9 bulan mulai Agu 2025) dan mengatribusikan ~1 jt di antaranya ke pola invalidasi sengaja: nonce bump, balance drain, allowance revoke, proxy trap. Estimasi paper: order yang dibatalkan menyelamatkan pemiliknya dari kerugian bersih ~$103,7 jt yang akan terkunci bila settle, dan membakar ~2,17 jt POL (~$162 rb) gas operator. Angka ini estimasi peneliti dengan aturan atribusi konservatif, bukan pengakuan kerugian platform — tapi mekanismenya (§2.7) terverifikasi dari trace on-chain, dan prosedur audit black-box yang sama menemukan kerentanan sekelas di tiga pasar prediksi lain. (Sumber: arXiv 2606.16852 & 2609.17902.)

Kasus pendukung yang lebih kecil/lebih baru: pasar Strategy menjual BTC (2026, dilaporkan ~$60–85 jt) resolve No lewat voting UMA ~98,6% meski penjualan 32 BTC di dalam jendela pasar kemudian terungkap lewat filing — sengketa "kejadian vs konfirmasi dalam jendela" (§2.1), kini gugatan perdata di New York (diajukan 3 Jul 2026; masih alegasi, belum putusan). Perlakukan sebagai contoh ambiguitas timing, bukan bukti manipulasi.

## 4. Checklist audit prediction market

**Semantik & resolusi (sebelum baca kode):**
- [ ] Setiap istilah kunci terdefinisi operasional; sumber resolusi resmi dinamai; ambang bukti eksplisit.
- [ ] Zona waktu, batas inklusif/eksklusif, dan "kejadian vs konfirmasi" eksplisit; cabang parsial/batal/unknown tertulis.
- [ ] Clarification di tengah pasar: siapa boleh, apakah bisa mengubah substansi, apakah memicu batal/50-50.
- [ ] Persamaan §1 dihitung dengan angka nyata: bond + biaya suara DVM + slashing efektif vs open interest & posisi maksimum. Bond/liveness diskalakan ke ukuran pasar?
- [ ] Konsentrasi suara DVM diukur (top-2/top-10 share stake aktif); pemilih berkepentingan di pasar yang sama teridentifikasi sebagai risiko tertulis.
- [ ] Jalur unknown/50-50 dan too-early: siapa bisa memicu, biaya vs keuntungan posisi kalah/delay dihitung.

**Kontrak adapter & oracle:**
- [ ] `resolve`/`reportPayouts` hanya dari oracle/adapter resmi; satu kali; payout vector divalidasi persis ([1,0]/[0,1]/[1,1]).
- [ ] `questionId`/ancillary data diikat hash terdaftar; jawaban pertanyaan lain tidak bisa dipakai ulang.
- [ ] Oracle tercatat di `prepareCondition` = adapter yang dimaksud; tidak ada `emergencyResolve` admin tanpa timelock/multisig.
- [ ] Redeem hanya dari jawaban final (liveness lewat tanpa dispute / DVM final), bukan proposal optimistik.
- [ ] Whitelist proposer (bila ada): kriteria, snapshot, dan jalur dispute tetap permissionless diverifikasi on-chain, bukan dari blog.

**CTF & akuntansi:**
- [ ] Invariant `YES+NO=1` difuzz di semua jalur: split, merge, redeem, convert, matching mint/burn.
- [ ] Matching tidak pernah menagih pasangan >$1; surplus <$1 didistribusikan eksplisit, fee terpisah.
- [ ] Partition/indexSet diturunkan/divalidasi dari condition terdaftar; tumpang tindih/kosong revert.
- [ ] `nonReentrant` + CEI di semua fungsi pengeluar ERC-1155/collateral (receive hook!).
- [ ] Collateral: fee-on-transfer/rebasing/daftar putih; saldo pool ≥ total kewajiban redeem di semua skenario termasuk 50-50.
- [ ] Rounding selalu memihak pool; dust tidak bisa dipanen berulang; redeem duplikat/indexSet ganda = 0.

**Neg-risk:**
- [ ] Tepat satu kaki YES dipaksa atomik; semua-NO dan dua-YES mustahil secara kode, bukan janji operasional.
- [ ] `convertPositions` difuzz untuk semua subset: nilai convert = nilai redeem di semua skenario pemenang; kaki pasar lain tidak bisa tercampur.
- [ ] Upgrade authority adapter + timelock dicek; satu jawaban UMA tidak bisa menyelesaikan kaki lain.

**Settlement & timing:**
- [ ] Jendela match→settle diukur; dana/allowance dikunci saat order atau risiko ghost-fill diterima tertulis.
- [ ] Nonce/expiry per-order; bump nonce massal, revoke allowance, drain saldo setelah match diuji sebagai serangan.
- [ ] Penutupan pasar saat hasil diketahui; proposal too-early; liveness efektif saat gas macet.
- [ ] Siapa menanggung gas revert settlement; serangan invalidasi massal tidak membakar operator tanpa batas.

## 5. Pelajaran untuk hunting

- **Scope dulu, seperti biasa.** Mayoritas nilai yang hilang di kelas ini hilang lewat resolusi, dan banyak program bug bounty mengecualikan "keputusan oracle/pasar" dari scope. Temuan semantik/ekonomi hanya layak dikejar bila program secara eksplisit memasukkan resolusi/manipulasi pasar; kalau tidak, itu riset, bukan laporan.
- **Target kode yang masih membayar:** adapter resolusi fork-an (auth callback, ikatan questionId), wrapper split/merge/convert buatan sendiri (partition, reentrancy ERC-1155, matching >$1), dan exchange CLOB fork (ghost fill). Fork Polymarket/UMA mewarisi desain, tapi wrapper baru adalah tempat bug baru lahir — sama seperti pola copy-paste verifier ZK kemarin.
- **Uji negatif wajib:** resolve oleh bukan-oracle harus revert; payout [2,0] harus revert; convert subset acak harus menjaga invariant; order yang di-invalidasi setelah match tidak boleh merugikan taker diam-diam. Tidak ada test negatif = belum diaudit.
- **Angka sebelum opini:** bond, liveness, konsentrasi DVM, open interest — empat angka itu menentukan apakah resolusi bisa dibeli. Hitung dulu, baru baca kode.

## Sumber

- AInvest, "Polymarket Faces $7 Million Manipulation Scandal" (Mar 2025): https://www.ainvest.com/news/polymarket-faces-7-million-manipulation-scandal-users-outraged-2503/
- DeFi Planet, "Polymarket Faces Controversy Over Alleged Governance Manipulation" (Mar 2025): https://defi-planet.com/2025/03/polymarket-faces-controversy-over-alleged-governance-manipulation-in-high-stakes-bet/
- Decrypt, "Polymarket Rules 'No' on $237M Controversial Bet Over Zelenskyy's Suit" (9 Jul 2025): https://decrypt.co/329210/polymarket-rules-no-237m-bet-zelenskyys
- CoinDesk, "Polymarket News: Power User Slams UMA as $200M Zelenskyy Suit Dispute Unfolds" (9 Jul 2025): https://www.coindesk.com/markets/2025/07/09/this-isnt-decentralized-says-polymarket-power-user-as-zelenskyys-suit-controversy-unfolds
- arXiv 2606.16852, "The Ghosts of Polymarket: When Off-Chain Matches Meet On-Chain Reverts" (2026): https://arxiv.org/pdf/2606.16852
- arXiv 2609.17902, "Ghost-Filled Orders: Detecting and Testing Atomicity Violations in Non-Custodial Prediction Markets" (2026): https://arxiv.org/html/2609.17902
- Phage Security, "The most common prediction market bugs (from real audits, not theory)": https://paragraph.com/@0x3b/pm-bugs
- Ringkasan mekanisme UMA/MOOV2 & whitelist proposer (cek ulang on-chain sebelum dipakai): https://predictiontool.ai/blog/how-polymarket-resolves-markets-uma
