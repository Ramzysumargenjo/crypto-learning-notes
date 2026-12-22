# Emergency/Rescue Withdrawal & Beacon-Proxy Shared Implementation

**Tanggal:** 22 Des 2026 · **Topik:** blast radius satu upgrade authority
**Rujuk silang:** `bug-hunting-proxy-upgradeability.md` (mekanik proxy/initializer), `bug-hunting-supply-chain.md` (kompromi signer/tooling), `bug-hunting-access-control.md`, `bug-hunting-failed-state-accounting.md`. File ini fokus ke yang belum dibahas di sana: **fungsi penyelamat itu sendiri sebagai senjata, dan beacon yang membuat satu keputusan admin berlaku ke ribuan vault sekaligus.**

## 0. Inti satu kalimat

Beacon proxy + `emergencyWithdraw`/`rescue`/`sweep` = **custody**. Siapa pun yang bisa (a) mengganti implementation beacon, atau (b) memanggil rescue dengan penerima bebas, bisa mengosongkan semua vault dalam hitungan menit — tanpa menemukan bug logika apa pun. Audit yang hanya membaca logika vault dan melewatkan dua permukaan ini melewatkan cara termahal protokol mati.

Kenapa beacon lebih berbahaya dari proxy biasa:

| | UUPS/Transparent per kontrak | Beacon proxy |
|---|---|---|
| Implementation disimpan | di tiap proxy | di **satu** beacon bersama |
| Satu upgrade mengubah | 1 kontrak | **semua** proxy yang menunjuk beacon itu |
| Biaya upgrade armada | N transaksi | 1 transaksi |
| Blast radius kompromi admin | 1 kontrak | seluruh armada, semua chain yang memakai signer sama |
| Sinyal on-chain | `Upgraded` per proxy | satu `Upgraded` di beacon — mudah terlewat kalau monitor hanya watch proxy |

Vault user adalah kasus terburuk: tiap user merasa punya "vault saya", padahal kodenya ditentukan satu pointer bersama. Deposit user ≠ kontrol user.

## 1. Pola kerentanan konkret

### 1.1 Beacon upgrade tanpa timelock / multisig lemah

**Rentan** — owner EOA atau multisig threshold rendah, upgrade berlaku seketika, tidak ada jendela reaksi user/monitor:

```solidity
// RENTAN: satu kunci (atau 2-dari-3 yang signer-nya tidak independen)
// mengganti logika SEMUA vault, efektif di blok yang sama.
contract VaultFactory is Ownable {
    UpgradeableBeacon public beacon;

    function updateVaultConfig(address newImpl) external onlyOwner {
        beacon.upgradeTo(newImpl); // tidak ada timelock, tidak ada allowlist impl,
                                   // tidak ada cek ukuran/selector, tidak ada delay
    }
}
// Implementation penyerang cukup ~2-3 KB:
//   sweepToken(address,address), batchSweepToken(...), exec(address,bytes)
// Karena vault = BeaconProxy, semua vault langsung menjalankan kode itu
// dengan storage & saldo masing-masing vault (delegatecall).
```

Tanda bahaya di audit: `upgradeTo`/`updateVaultConfig`/`setImplementation` bisa dipanggil hari ini juga; owner = EOA; multisig 2-of-3 dengan signer satu tim/satu perangkat/satu proses approval; owner yang sama juga pegang treasury, keeper, fee receiver (satu kompromi = semua kuasa); tidak ada event monitoring.

**Fixed** — pisahkan kuasa, beri delay, kunci implementation yang boleh dipasang:

```solidity
// FIXED: upgrade = propose -> timelock -> execute, oleh multisig threshold
// tinggi yang signer-nya independen; pause terpisah & lebih cepat dari upgrade.
contract BeaconUpgradeTimelock is TimelockController {
    // proposer/executor = multisig 4-of-7 (signer beda perangkat & lokasi)
    // minDelay = 72 jam: user bisa exit, monitor bisa alarm sebelum berlaku
    constructor(address[] memory proposers, address[] memory executors)
        TimelockController(72 hours, proposers, executors, address(0)) {}
}

contract VaultFactory is Ownable {
    UpgradeableBeacon public immutable beacon;
    mapping(address => bool) public approvedImpl; // diisi hanya via timelock

    // hanya timelock yang jadi owner factory; tidak ada jalur upgrade instan
    function updateVaultConfig(address newImpl) external onlyOwner {
        require(approvedImpl[newImpl], "impl not approved");
        require(newImpl.code.length > 0, "not a contract");
        beacon.upgradeTo(newImpl);
        emit BeaconUpgraded(newImpl, block.timestamp);
    }
}
```

Catatan jujur: timelock bukan obat kompromi signer (lihat Radiant §3.2 — tim mereka sendiri bilang belum tentu mencegah). Timelock membeli **waktu deteksi + exit user**, bukan keamanan kunci. Dua-duanya wajib, tidak saling menggantikan.

### 1.2 `emergencyWithdraw` penerima sembarang

Fungsi darurat yang sah tujuannya satu: mengembalikan dana **ke pemiliknya** saat logika normal macet. Begitu penerima jadi parameter bebas, fungsi itu adalah `drain(to)` dengan nama sopan.

```solidity
// RENTAN: admin (atau siapa pun yang lolos modifier) menunjuk penerima bebas.
// Satu kompromi kunci = semua posisi LP/NFT/token pindah ke wallet penyerang.
function emergencyWithdraw(address token, uint256 amount, address to)
    external onlyOwner
{
    IERC20(token).safeTransfer(to, amount);
}
function emergencyWithdrawNFT(address nft, uint256 tokenId, address to)
    external onlyOwner
{
    IERC721(nft).safeTransferFrom(address(this), to, tokenId);
}
```

**Fixed** — penerima dikunci ke pemilik tercatat / alamat immutable, jumlah dibatasi hak pemilik, dan jalur darurat tidak boleh lebih berkuasa dari jalur normal:

```solidity
// FIXED: penerima tidak pernah parameter. Dana hanya bisa pulang ke owner
// vault yang tercatat saat deposit; admin hanya bisa memicu, tidak menunjuk.
contract UserVault {
    address public immutable vaultOwner;      // dikunci saat initialize
    address public immutable emergencyExit;   // opsional: cold wallet user sendiri

    function emergencyWithdraw(address token) external {
        require(msg.sender == vaultOwner || msg.sender == guardian, "no");
        uint256 bal = IERC20(token).balanceOf(address(this));
        // ke vaultOwner, titik. Tidak ada `to`.
        IERC20(token).safeTransfer(vaultOwner, bal);
        emit EmergencyWithdraw(token, bal, vaultOwner);
    }
}
```

Varian sah lain: emergency mode membuka **self-service exit untuk semua user ke alamat mereka sendiri** (pola Exodus/exit bridge) — admin menyalakan mode, user menarik miliknya dengan bukti saldo. Yang tidak pernah sah: admin menarik milik user ke alamat pilihan admin.

Uji cepat saat audit: grep `emergency`, `rescue`, `sweep`, `recover`, `withdrawAll`, `drain` → untuk tiap fungsi jawab: *siapa bisa panggil, penerima ditentukan siapa, token apa saja, ada cap/jeda/event?* Kalau penerima = parameter dan caller = satu kunci → temuan kritis, bukan catatan.

### 1.3 `rescue`/`sweep` tanpa whitelist token

Alasan resmi rescue: user salah kirim token ke kontrak. Tanpa whitelist, rescue menyapu juga aset inti protokol (reserve, collateral, LP NFT) — persis yang dilakukan implementation penyerang DexFi (`sweepToken`/`batchSweepToken`/`exec`).

```solidity
// RENTAN: "token nyasar" yang bisa disapu termasuk reserve & collateral.
function rescueTokens(address token, address to) external onlyOwner {
    IERC20(token).safeTransfer(to, IERC20(token).balanceOf(address(this)));
}
function exec(address target, bytes calldata data) external onlyOwner {
    (bool ok, ) = target.call(data); // arbitrary call = kuasa tak terbatas:
    require(ok);                     // approve, transferFrom, upgrade, apa saja
}
```

**Fixed** — whitelist terbalik: aset inti **dilarang** disentuh rescue, penerima dikunci ke treasury timelock, arbitrary call dilarang total di kontrak pemegang dana user:

```solidity
// FIXED
mapping(address => bool) public isCoreAsset; // reserve/collateral/LP: tidak bisa di-rescue
address public immutable rescueTreasury;      // timelock, bukan EOA admin

function rescueTokens(address token) external onlyGuardian {
    require(!isCoreAsset[token], "core asset");
    uint256 bal = IERC20(token).balanceOf(address(this));
    IERC20(token).safeTransfer(rescueTreasury, bal);
    emit Rescued(token, bal);
}
// TIDAK ADA exec()/arbitrary call. Kalau butuh, itu bukan vault — itu wallet admin.
```

Pelajaran Saros (§3.4) menambah satu lapis: rescue yang **baru ditambahkan** lewat upgrade program/kontrak, dengan satu rescue key hardcoded, akan terlihat persis seperti exploit oleh monitor eksternal — dan kalau key itu bocor, tidak bisa dibedakan dari tim sendiri. Rescue key = kunci custody; perlakukan setara upgrade authority (multisig, rotasi, pengumuman sebelum aktif).

### 1.4 Pause guardian tunggal (dan pause yang tidak menghentikan upgrade)

Pause adalah rem; upgrade adalah setir. Dua kegagalan umum: (a) satu guardian EOA bisa pause selamanya (DoS/griefing, dana user terkunci), (b) pause menghentikan deposit/withdraw user tapi **tidak** menghentikan upgrade/rescue admin — rem hanya untuk user, penyerang tetap jalan.

```solidity
// RENTAN: satu EOA pause tanpa batas waktu; upgrade & rescue tidak ikut berhenti.
function pause() external onlyGuardian { _pause(); }
function updateVaultConfig(address i) external onlyOwner { beacon.upgradeTo(i); } // tetap jalan saat paused
```

**Fixed** — pause cepat tapi terbatas, unpause & upgrade lambat dan kolektif, dan saat paused kuasa admin atas dana ikut membeku kecuali exit user:

```solidity
// FIXED
uint256 public pauseExpiresAt;
function pause() external onlyGuardian {          // guardian multisig kecil, reaksi cepat
    _pause();
    pauseExpiresAt = block.timestamp + 72 hours;  // auto-expire: tidak bisa kunci dana selamanya
    emit Paused(msg.sender, pauseExpiresAt);
}
function unpause() external onlyTimelock { _unpause(); } // kolektif + delay

function updateVaultConfig(address i) external onlyOwner {
    require(!paused(), "paused: upgrade frozen"); // rem berlaku juga untuk admin
    ...
}
function emergencyWithdraw(address token) external { /* tetap boleh saat paused,
    tapi hanya ke vaultOwner (lihat 1.2) — exit user tidak pernah ikut dibekukan */ }
```

Prinsip asimetri yang benar: **menghentikan protokol boleh cepat & sempit; mengubah kode/memindahkan dana harus lambat & kolektif; exit user ke alamatnya sendiri tidak boleh bisa dimatikan admin.**

## 2. Checklist audit praktis

Jalankan urut ini sebelum membaca logika bisnis. Semua jawaban harus dari chain/kode, bukan dokumen marketing.

**A. Peta kuasa (siapa pegang apa)**
- [ ] Enumerasi semua fungsi privileged: `upgradeTo`, `updateVaultConfig`, `setImplementation`, `emergency*`, `rescue*`, `sweep*`, `recover*`, `pause/unpause`, `setFeeReceiver`, `addKeeper/addSubs`, `transferOwnership`, `exec`/arbitrary call.
- [ ] Untuk tiap fungsi: caller persisnya siapa (EOA / Safe / timelock / factory)? Telusuri rantai owner sampai ujung: beacon.owner → factory.owner → Safe/timelock → signer.
- [ ] Satu Safe/kunci yang sama pegang upgrade + treasury + keeper + fee? = satu kompromi, semua kuasa (DexFi). Catat sebagai temuan desain, bukan "admin terpercaya".
- [ ] Beacon dipakai berapa proxy, di berapa chain, signer sama di semua chain? Hitung blast radius dalam dolar: TVL semua proxy × semua chain.
- [ ] Implementation saat ini: alamat, ukuran bytecode, terverifikasi? Selector apa saja yang terekspos (bandingkan dengan yang diharapkan)? Implementation kecil (±2-3 KB) dengan `sweep/exec` di vault yang seharusnya ±23 KB = alarm.

**B. Upgrade authority**
- [ ] Threshold multisig berapa (2-of-3 = lemah untuk custody; target ≥4-of-7 untuk upgrade dana user)? Signer independen (beda orang/perangkat/lokasi/proses) atau satu tim satu laptop?
- [ ] Ada timelock? Berapa lama (≥48-72 jam untuk upgrade)? Berlaku untuk **semua** jalur upgrade, termasuk `updateVaultConfig` di factory dan beacon kedua (profit/storage beacon DexFi juga di-upgrade)?
- [ ] Implementation baru harus masuk allowlist/verified dulu, atau alamat apa pun diterima?
- [ ] Signer memverifikasi calldata di perangkat terpisah (decode `upgradeTo(newImpl)` + cek bytecode impl), atau blind-sign hash? (Radiant/Bybit pattern.)
- [ ] Rencana rotasi signer & pencabutan kuasa kalau satu signer diduga bocor — sudah pernah dilatih, berapa menit eksekusinya?

**C. Emergency / rescue / sweep**
- [ ] Penerima dikunci ke mana: vaultOwner tercatat / treasury timelock immutable / **parameter bebas (kritis)**?
- [ ] Token yang bisa disentuh: whitelist nyasar saja, atau termasuk reserve/collateral/LP NFT (kritis)?
- [ ] Ada cap jumlah, jeda, persetujuan kedua, event per pemanggilan?
- [ ] Rescue key tunggal hardcoded? Kapan ditambahkan (upgrade baru-baru ini = permukaan baru)? Bisa dirotasi tanpa upgrade?
- [ ] Emergency mode membuka exit user sendiri, atau admin yang memindahkan dana user?

**D. Pause**
- [ ] Siapa bisa pause (guardian tunggal EOA?), siapa unpause, ada auto-expire?
- [ ] Saat paused: upgrade/rescue admin ikut beku? Exit user ke alamat sendiri tetap jalan?
- [ ] Pause pernah diuji di fork/mainnet drill, atau hanya ada di kode?

**E. Monitoring & respons (deteksi harus lebih cepat dari drain)**
- [ ] Alert real-time untuk: event `Upgraded(address)` di **beacon** (bukan hanya proxy), `OwnershipTransferred`, perubahan fee receiver, penambahan keeper/sub, pemanggilan `emergency*`/`rescue*`/`sweep*`, Safe `ExecutionSuccess` dengan target factory/treasury/keeper.
- [ ] Alert sampai ke manusia yang bisa pause dalam <5 menit, 24/7? DexFi: upgrade pertama 20:43 UTC, alert publik Blockaid 21:07-21:12 UTC — drain sudah jalan ±25 menit.
- [ ] Runbook: pause dulu atau rotasi signer dulu? Siapa pegang guardian key di luar jam kerja? Alamat implementation aman terakhir tercatat di mana untuk rollback?
- [ ] Setelah insiden: beacon sudah dikembalikan ke kode aman **di semua chain** dan dikonfirmasi pihak independen, atau baru satu chain? Jangan nyatakan aman dari satu transaksi.

**F. Bukti sebelum presentasi (gate BOS)**
- [ ] Scope + exclusion + duplikat + fee/KYC dicek dulu; temuan kuasa-admin sering di luar scope bug bounty ("centralization risk" dikecualikan) — baca exclusion sebelum menulis laporan.
- [ ] PoC di fork: upgrade beacon ke impl sweep → vault korban terkuras; kontrol: tanpa kuasa upgrade, serangan gagal. Bedakan **bug terbukti** vs **risiko desain/centralization** — jangan bungkus yang kedua sebagai yang pertama.

## 3. Contoh hack nyata 2024-2026

### 3.1 DexFi (DexFinance) — 20 Des 2026, >$1,2 jt, beacon + emergency withdrawal

- **Apa:** beacon vault di-upgrade ke kode penyerang di Robinhood Chain 20:43:46, Base 20:47:17, Arbitrum 20:49:47 UTC — tiga chain ±6 menit; gelombang kedua 20:56-21:02 UTC. Kode baru emergency-withdraw posisi LP Uniswap V3/Aerodrome user ke satu wallet penyerang; Blockaid estimasi >$1,2 jt saat serangan masih jalan (≈85% dari $1,42 jt TVL vault tiga chain per DefiLlama 19:39 UTC; 2.640 vault: 1.991 Base + 622 Robinhood + 27 Arbitrum).
- **Akar masalah:** bukan bug outsider. Upgrade adalah panggilan admin biasa: Safe **2-of-3** pemilik factory memanggil `updateVaultConfig` → `UpgradeableBeacon.upgradeTo(implPenyerang)`. Implementation baru ±2,8 KB (vs ±23 KB asli) mengekspos `sweepToken`, `batchSweepToken`, `exec`. Dua signer yang sama menandatangani semua transaksi; cara tanda tangan diperoleh **belum terkonfirmasi publik**. Safe yang sama juga menguasai treasury (fee receiver dialihkan 100% ke penyerang 20:33 UTC, sebelum upgrade) dan keeper (penyerang ditambah sebagai sub-account) — kuasa tidak dipisah, tidak ada timelock yang memberi jendela reaksi.
- **Lanjutan (per 21 Des):** DexFi mengonfirmasi serangan, memperlakukan dua akun signer sebagai compromised dan menggantinya di lima network (Ethereum, Avalanche, Base, Arbitrum, Robinhood Chain). Di Base beacon diarahkan ke kode lain 01:26:31 UTC 21 Des dan vault manager di-pause 01:27:12 UTC — **belum terkonfirmasi** itu switch-back aman di semua chain; vault tetap harus dianggap tidak aman sampai DexFi/firma keamanan mengonfirmasi.
- **Sumber:** Panda Security (tracing on-chain Base/Arbitrum, diakses 22 Des 2026) https://panda-security.vercel.app/blog/dexfi-safe-signed-beacon-upgrade-lp-drain/ · OnchainBeat 20 Des 2026 https://onchainbeat.com/news/2026/12/dexfi-exploit-drains-more-than-1-2m-from-user-vaults/ · CryptoNews 20-21 Des 2026 https://cryptonews.mobile/news/dexfi-vault-exploit-drains-users-three-chains

### 3.2 Radiant Capital — 16 Okt 2024, ±$50 jt, multisig ditipu menandatangani upgrade/ownership

- **Apa:** pasar lending Arbitrum & BNB Chain dikuras ±$50 jt setelah penyerang mengambil alih kontrak pengendali pool lewat transaksi yang ditandatangani signer sah.
- **Akar masalah:** threshold rendah + signer tidak independen secara perangkat. Admin multisig 3-of-11 (Arbitrum/BNB) / 3-of-9 (Ethereum/Base); malware (INLETDRIFT, via Telegram menyamar mantan kontraktor, mulai 11 Sep 2024) di perangkat tiga signer menampilkan transaksi rutin di UI Safe/simulasi sementara hardware wallet menandatangani `transferOwnership` penyerang. Pause otomatis sempat jalan di Ethereum/BNB dalam 22 detik, tapi penyerang tetap mengambil BNB ±2 menit kemudian dengan bypass pause + upgrade implementation — pause yang tidak membekukan jalur admin tidak menghentikan apa-apa. Pasca-insiden Radiant naik ke 4-of-7, timelock minimum 72 jam, pisah peran — sambil mengakui timelock belum tentu mencegah serangan signer-device seperti ini.
- **Sumber:** Guardian Security (ringkasan post-mortem Radiant) https://guardian.security/blog/radiant-capital-hack-explained/ · defi-intel 16 Okt 2024 https://defi-intel.com/incidents/radiant-capital-2024/

### 3.3 ZKSwap — 9 Jul 2025, ±$5 jt, emergency withdrawal (Exodus Mode) tanpa verifikasi bukti

- **Apa:** bridge L1 ZKSwap dikuras ±$5 jt lewat mekanisme emergency withdrawal-nya sendiri.
- **Akar masalah:** jalur darurat lebih lemah dari jalur normal. Di Exodus Mode user seharusnya membuktikan saldo di state root L2 terakhir terverifikasi (2 Feb 2025) sebelum `exit()` membayar; `verifyExitProof()` ternyata tidak melakukan verifikasi kriptografis sungguhan, jadi bukti palsu diterima, saldo exit digelembungkan berulang, lalu withdrawal biasa mengekstrak ±$5 jt. Pelajaran: **audit jalur emergency seketat jalur utama** — fungsi yang hanya dipakai saat krisis adalah fungsi yang paling jarang diuji dan paling berharga diserang. Beda kelas dari DexFi (ini bug verifikasi, bukan kunci bocor), tapi permukaan sama: emergency withdrawal.
- **Sumber:** Blockaid (analisis exploit 9 Jul 2025) https://blockaid.io/blog/how-zkswaps-5m-exploit-couldve-been-prevented-with-onchain-monitoring

### 3.4 Saros (Solana) — 21 Des 2026, 135.600 USDC, rescue key: exploit atau tim sendiri tidak bisa dibedakan

- **Apa:** Blockaid menandai exploit: satu wallet menyapu USDC dari pool Saros via instruksi token-rescue — 68.363,73 USDC dari 3 pool saat alert, total terhitung 135.599,98 USDC dalam 25 panggilan RescueToken. Saros kemudian menyatakan itu tim sendiri: upgrade legacy pool untuk memulihkan likuiditas nyangkut, bukan exploit.
- **Akar masalah (desain, terlepas siapa pelakunya):** rescue baru ditambahkan sehari sebelumnya (commit 20 Des 10:44 UTC, program di-upgrade upgrade-authority 12:35 UTC, <15 jam sebelum sweep pertama), dengan **satu rescue key hardcoded** yang boleh menyapu token di authority pool (di luar dua reserve trading). Dari chain saja, sweep oleh tim dan sweep oleh pencuri key terlihat identik; Saros pun tidak menjelaskan tujuan USDC/pengembalian ke LP dalam post awalnya. Rescue tanpa pengumuman, tanpa multisig, tanpa penerima terkunci yang terverifikasi publik = alarm exploit yang sah — dan kalau key bocor betulan, tidak ada yang bisa membedakannya sampai terlambat.
- **Sumber:** OnchainBeat 21 Des 2026 https://onchainbeat.com/news/2026/12/saros-exploit-alert-points-at-the-amm-s-own-rescue-key/ · CoinTurk 21 Des 2026 https://en.coin-turk.com/saros-amm-exploit-drains-135600-usdc-from-solana-pools-using-token-rescue-function/

Kasus terkait yang sudah dibahas di file lain, jangan diulang: Kinto Jul 2025 ($1,55 jt, proxy tak ter-inisialisasi → backdoor upgrade → mint) ada di ranah `bug-hunting-proxy-upgradeability.md`; kompromi signer via supply-chain (Bybit/Radiant sisi malware) di `bug-hunting-supply-chain.md`.

## 4. Pola yang berulang — untuk hunting

1. **Hitung kuasa dulu, logika belakangan.** Satu `grep` untuk `upgradeTo|emergency|rescue|sweep|exec|pause` + telusuri owner sampai signer memberi peta blast radius dalam menit. Protokol dengan 2-of-3 tanpa timelock yang memegang dana user adalah temuan desain kritis walau kodenya bersih.
2. **Beacon = pengali.** Temuan "admin bisa upgrade" di proxy tunggal mungkin medium/centralization; di beacon berisi ribuan vault multi-chain dengan signer sama, itu custody seluruh protokol. Selalu kalikan: jumlah proxy × chain × TVL.
3. **Emergency adalah permukaan serangan kelas satu.** Penerima bebas, token tanpa whitelist, bukti exit tak terverifikasi, rescue key tunggal — empat varian di atas semuanya sudah membayar penyerang nyata 2024-2026.
4. **Pause yang tidak membekukan admin bukan rem.** Uji: saat paused, apakah upgrade/rescue/transferOwnership masih jalan? Radiant membuktikan penyerang memakai celah itu dalam 2 menit.
5. **Deteksi kalah cepat dari drain.** DexFi ±25 menit dari upgrade pertama ke alert publik; drain selesai sebelum respons. Tanpa alert `Upgraded` di beacon + guardian siap pause <5 menit, timelock adalah satu-satunya jendela — dan DexFi tidak punya keduanya.
6. **Jujur soal kelas temuan.** Kunci bocor/signer ditipu ≠ bug kode; banyak program mengecualikan centralization/admin-key risk. Scope+exclusion dulu, PoC+kontrol, baru presentasi — pisahkan "terbukti bisa dikuras oleh pemegang kuasa" dari "% diterima program".
