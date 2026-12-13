# Bug Hunting Deep-Dive — Transient Storage (EIP-1153)

**Tanggal:** 13 Des 2026 · **Posisi di rencana:** katalog basics §1.1–1.14 + spesialisasi bridge/vault/perps sudah semua punya deep-dive; ini topik berikutnya yang belum — dipilih karena exploit nyatanya baru (zkLink Nova, 28 Okt 2026) dan pola yang sama muncul di audit lending/bridge era Cancun. Bahasa Indonesia, padat, praktis.

## 0. Satu kalimat yang menyelamatkan uang

**Transient storage bukan memory. Ia storage yang umurnya satu transaksi.**

- Memory mati saat call frame return. Transient slot (`TSTORE`/`TLOAD`, EIP-1153, Cancun/Dencun Mar 2024) **hidup melewati semua call dalam satu transaksi** — termasuk call berikutnya yang terpisah, callback dari kontrak tak tepercaya, dan re-entry — lalu hilang di akhir transaksi.
- Scope: per alamat kontrak yang sedang dieksekusi (konteks eksekusi). `delegatecall` menjalankan kode orang lain **di konteksmu** → kode itu bisa membaca/menulis transient slot-mu. Proxy: transient milik alamat proxy, bukan implementation.
- Biaya ~100 gas vs `SSTORE` ~20.000 — makanya dipakai untuk reentrancy lock, flash accounting (Uniswap v4), dan "konteks sementara" antar-call.
- Revert sebuah frame membatalkan `TSTORE` yang dibuat frame itu (seperti storage biasa). `STATICCALL` tidak bisa `TSTORE`.
- Solidity: keyword `transient` (0.8.28+) atau assembly `tstore(slot, val)` / `tload(slot)`. Compiler memberi warning untuk `tstore` di inline assembly sejak 0.8.24 — warning itu ada alasannya.

Model mental yang benar: **setiap transient slot adalah variabel global per-transaksi yang bisa dibaca/ditulis ulang oleh siapa pun yang berhasil menjalankan kode di konteks kontrakmu, dan nilainya tidak pernah reset sendiri.**

## 1. Empat pola kerentanan konkret

### 1.1 Stale authorization reuse — "sudah diverifikasi" dari call sebelumnya (pola zkLink)

Fungsi memvalidasi dirinya dengan nilai transient yang ditulis callback pada call yang sama. Kalau slot tidak di-clear sebelum/setelah cek, call kedua dalam transaksi yang sama mewarisi otorisasi call pertama.

```solidity
// RENTAN — pola zkLink Nova Arbitrator (disederhanakan)
bytes32 transient finalizeMessageHash; // ditulis receiveMessage()
bool transient claiming;

function receiveMessage(bytes calldata msg_) external onlyGateway {
    finalizeMessageHash = keccak256(msg_); // tstore, tidak pernah di-clear
}

function claimMessage(address target, bytes calldata data) external onlyRelayer {
    claiming = true;
    Address.functionCall(target, data); // target+calldata dari pemanggil!
    // Cek: hash transient harus cocok dengan argumen call INI.
    // Masalah: kalau call ini tidak memicu receiveMessage,
    // slot masih berisi hash dari claim SEBELUMNYA dalam tx yang sama.
    require(finalizeMessageHash == keccak256(abi.encode(target, data)), "bad hash");
    claiming = false; // finalizeMessageHash TIDAK di-reset
}
```

Serangan: claim pertama yang sah (hash terisi) → claim kedua dengan argumen yang hash-nya sama tapi target diganti ke gateway privileged → kontrak menjalankan `sendMessage(syncBatchRoot palsu)` dengan identitasnya sendiri, cek hash lolos memakai sisa claim pertama.

```solidity
// AMAN — clear SEBELUM interaksi + konsumsi sekali pakai + ikat ke call ini
function claimMessage(address target, bytes calldata data) external onlyRelayer {
    require(!claiming, "reentrant");
    claiming = true;
    finalizeMessageHash = bytes32(0);          // mulai dari kosong, selalu
    Address.functionCall(target, data);
    bytes32 got = finalizeMessageHash;
    finalizeMessageHash = bytes32(0);          // konsumsi: sekali pakai
    claiming = false;
    require(got != bytes32(0) && got == keccak256(abi.encode(target, data)), "bad hash");
}
```

Aturan: **cek yang membaca transient membuktikan sesuatu terjadi di suatu tempat dalam transaksi ini — bukan di call ini.** Kalau buktinya harus dari call ini, slot wajib kosong di awal call dan dikonsumsi (di-nol-kan) saat dibaca.

### 1.2 Slot aliasing / collision — satu slot, dua makna (pola SIR.trading)

Slot transient dipakai ulang untuk dua data berbeda (mis. alamat pool tepercaya dan jumlah mint), atau dua library/fitur memilih slot yang sama karena slot dipilih manual (`0x01`) bukan turunan hash namespace.

```solidity
// RENTAN — slot 0x01 dipakai untuk alamat DAN amount
function mint(uint256 amount, address pool) external {
    assembly { tstore(0x01, pool) }        // simpan pool tepercaya
    _callback(amount);                      // di dalam: tstore(0x01, amount)
    address trusted;
    assembly { trusted := tload(0x01) }     // sekarang isinya amount penyerang
    require(msg.sender == trusted);         // amount = alamat penyerang → lolos
}
```

```solidity
// AMAN — slot namespace unik per makna, tidak pernah dipakai ulang
uint256 constant POOL_SLOT   = uint256(keccak256("vault.trustedPool")) - 1;
uint256 constant AMOUNT_SLOT = uint256(keccak256("vault.mintAmount")) - 1;
```

Aturan: grep semua `tstore(` di repo + dependency yang di-`delegatecall`; buat tabel slot → makna → penulis → pembaca. Dua makna satu slot = temuan. Slot kecil (`0`, `1`, `2`) yang dipilih manual adalah bendera merah — tabrakan dengan storage layout biasa dan antar-library.

### 1.3 Lock poisoning — guard transient dimatikan dari dalam

Reentrancy lock transient hanya sekuat kode yang tidak bisa menyentuhnya. Tiga cara ia mati:

1. **Delegatecall ke kode tak tepercaya** (plugin, hook, module, facet Diamond): kode itu berjalan di konteksmu dan bisa `tstore(LOCK_SLOT, 0)` lalu re-enter.
2. **Lock di-clear sebelum interaksi selesai** (clear di tengah, lalu external call lagi).
3. **Lock per-fungsi, state bersama**: fungsi A terkunci, fungsi B yang berbagi state tidak — cross-function reentrancy tetap jalan (lihat deep-dive reentrancy).

```solidity
// RENTAN — plugin delegatecall bisa mematikan lock-nya sendiri
modifier nonReentrantT() {
    assembly { if tload(LOCK) { revert(0,0) } tstore(LOCK, 1) }
    _;
    assembly { tstore(LOCK, 0) }
}
function withdrawWithPlugin(address plugin, bytes calldata d) external nonReentrantT {
    plugin.delegatecall(d); // plugin: tstore(LOCK,0); vault.withdraw(); // lolos
    _payOut(msg.sender);
}
```

Fix bukan lock yang lebih pintar — fix-nya: **jangan delegatecall kode tak tepercaya di dalam fungsi yang dilindungi lock**, atau perlakukan plugin sebagai bagian dari TCB dan audit setara kode sendiri. Untuk callback biasa (bukan delegatecall), kontrak penyerang tidak bisa menyentuh slot-mu (scope per alamat) — lock transient aman di sana, dan justru itu use-case kanonisnya.

### 1.4 Flash accounting yang tidak settle — delta transient bocor antar-operasi

Pola Uniswap v4: delta token dicatat transient selama `unlock` callback, wajib nol sebelum lock ditutup. Bug-nya: jalur yang membiarkan delta tidak nol, delta yang bisa di-offset oleh operasi tak terkait dalam transaksi yang sama, atau hook yang menulis delta atas nama orang lain.

```solidity
// RENTAN — settle hanya mengecek delta pemanggil, bukan semua delta
function unlock(bytes calldata data) external {
    _setUnlocked(true);
    ICallback(msg.sender).unlockCallback(data); // swap, mint, burn di sini
    require(_deltaOf(msg.sender) == 0, "unsettled"); // delta hook/pool lain bocor
    _setUnlocked(false);
}
```

Aturan audit: hitung **semua** akun delta yang bisa disentuh callback (per currency, per hook, per pool), dan buktikan invariant "semua delta nol saat lock ditutup" dengan invariant test yang handler-nya mencakup hook jahat. Delta yang tersisa di akhir transaksi hilang begitu saja — yang hilang adalah aset yang seharusnya dibayar.

## 2. Checklist audit transient storage

**Inventarisasi dulu, vonis kemudian:**

- [ ] Grep `tstore`, `tload`, `transient` di seluruh repo **termasuk library yang di-delegatecall dan hook/plugin yang bisa dipasang pengguna**. Tabel: slot | makna | siapa menulis | siapa membaca | kapan di-clear.
- [ ] Ada slot yang dipakai >1 makna, atau slot manual kecil (`0x00`–`0xff`)? → aliasing (§1.2).
- [ ] Setiap slot otorisasi/hash/flag: apakah di-nol-kan **sebelum** interaksi dan dikonsumsi saat dibaca? Kalau hanya "di-set saat callback, dicek setelahnya" tanpa clear → stale reuse (§1.1).
- [ ] Uji wajib dua-call-satu-transaksi: panggil fungsi target dua kali dalam satu tx, call kedua tanpa pemicu sah (tanpa callback/receiveMessage). Call kedua harus revert. Ini PoC zkLink dalam satu test.
- [ ] Ada `delegatecall` (plugin/hook/module/facet/7702 delegate) yang bisa dieksekusi selagi lock/flag transient aktif? Kode itu bisa menulis semua slot-mu (§1.3).
- [ ] Lock mencakup **semua** fungsi yang berbagi state, termasuk view yang dibaca protokol lain (read-only reentrancy)? Lock di-clear hanya setelah interaksi terakhir?
- [ ] Flash accounting: invariant semua-delta-nol dibuktikan, termasuk delta yang dibuat hook atas nama pihak lain (§1.4)?
- [ ] Nilai transient diasumsikan segar padahal bisa diisi call sebelumnya oleh siapa pun yang bisa memanggil fungsi penulisnya? Petakan siapa yang bisa mengisi setiap slot — relayer publik tanpa access control yang mengisi slot otorisasi adalah separuh exploit zkLink.
- [ ] Fungsi privileged yang menjalankan target+calldata dari pemanggil (`functionCall(target, data)`) dengan identitas kontrak sendiri? Itu arbitrary-call; transient check setelahnya tidak menyelamatkannya kalau slot bisa basi.
- [ ] Chain target mendukung Cancun? `TSTORE` di chain tanpa EIP-1153 = revert/invalid opcode. Cek deployment di semua chain, bukan hanya mainnet.
- [ ] Upgrade proxy: implementation baru memakai slot transient yang sama dengan makna berbeda dari versi lama dalam transaksi upgrade+call yang sama (multicall)?

**Deteksi otomatis:** Slither 0.11.x sudah paham transient storage tapi tidak ada detector stale-reuse yang matang — ini wilayah manual review + PoC dua-call. Dedaub (Okt 2024) menemukan ~250 kontrak memakai transient storage; >50% reentrancy guard, 8,3% auth check — kategori auth check itulah yang paling berbahaya per §1.1. Pengukuran Uniswap v4 hooks (Jul 2026): 241 dari 1.756 hook unik (13,7%) memakai transient storage, nol misuse high-confidence — ekosistem besar umumnya benar; target audit adalah protokol kecil yang menulis assembly sendiri.

## 3. Contoh hack nyata

### 3.1 zkLink Nova — 28 Okt 2026, ~$783 rb (Ethereum)

- **Akar:** dua cacat bergabung. (1) `Arbitrator.claimMessage` mengecek `finalizeMessageHash` transient yang **tidak pernah di-reset** — hash claim sah pertama tetap di slot. (2) Entry point `SyncL2TxHashRelayer.claimPrimaryChainSyncL2TxHashMessage` publik tanpa access control, meneruskan target+calldata pilihan pemanggil ke `claimMessage`, yang menjalankannya dengan identitas Arbitrator sendiri.
- **Jalur:** satu transaksi, dua claim. Claim pertama sah (Linea) mengisi hash. Claim kedua: argumen hash sama, tapi target diganti `EthereumGateway.sendMessage` berisi `syncBatchRoot` palsu → lolos `onlyArbitrator`/`onlyGateway` karena yang memanggil memang Arbitrator → root Merkle penyerang terpasang → 12 withdrawal (1 ETH + 11 ERC-20, total 22,43 ETH + token) dengan proof buatan sendiri. Gas serangan < $3. Tidak ada kunci bocor, tidak ada kriptografi yang patah.
- **Pelajaran:** cek transient membuktikan "terjadi di transaksi ini", bukan "terjadi di call ini". Detection rule Threadlinqs (11 Des 2026): ≥2 `claimMessage` + `syncBatchRoot` + `receiveMessage` lebih sedikit dari claim dalam satu tx = pola serangan.

### 3.2 SIR.trading — 30 Mar 2025, ~$355 rb (seluruh TVL)

- **Akar:** slot transient dipakai melewatkan pool + amount ke callback, **dipakai ulang untuk dua nilai dan tidak pernah di-clear**. Karena transient hidup sepanjang transaksi, callback membaca slot yang dikira kontrak masih segar — nilai yang dikendalikan penyerang terbaca sebagai data tepercaya.
- **Pelajaran:** ini §1.2 murni. Mental model "transient = memory" adalah bug-nya; EIP-1153 dan docs Solidity sama-sama memperingatkan lifetime per-transaksi, dan tetap ada yang kena setahun setelah Dencun.

### 3.3 Bukan transient, tapi keluarga yang sama — Hylo, 11 Des 2026, ~$5,19 jt net

Dicatat sebagai analog stale-state, **bukan** exploit EIP-1153: hyloSOL dinilai live di jalur swap dan stored-per-epoch di jalur mint/redeem; donasi flash-loaned menggerakkan harga live +13% sementara harga stored diam, celahnya diarbitrase 11x dalam 12 detik (detail di riset-2026-12-13.md). Benang merah dengan §1.1: **state yang ditulis di satu konteks waktu dibaca sebagai kebenaran di konteks lain tanpa validasi ulang.** Audit transient dan audit dual-price adalah pertanyaan yang sama: siapa yang bisa menggerakkan nilai ini, kapan, dan siapa yang membacanya sebagai otoritas?

Catatan jujur: per Des 2026 hanya dua exploit produksi yang terkonfirmasi murni transient-storage (SIR, zkLink). Kelas ini muda dan adopsi assembly manual masih sempit — nilai auditnya ada di protokol Cancun-era yang menulis `tstore` sendiri untuk auth/konteks, bukan di pengguna lock standar OpenZeppelin.

## 4. PoC Foundry — kerangka uji wajib

```solidity
// Satu test yang menangkap §1.1 di protokol mana pun:
function test_staleTransientReuse() public {
    Attacker atk = new Attacker(arbitrator, relayer, gateway);
    // Di dalam SATU transaksi (satu call ke atk):
    // 1) claim sah -> slot hash terisi
    // 2) claim kedua tanpa receiveMessage, target = gateway privileged
    // Protokol aman: langkah 2 revert. Rentan: syncBatchRoot palsu terpasang.
    vm.expectRevert(); // sesuaikan: target aman harus menolak claim kedua
    atk.attack();
}
```

Tambahan wajib: (a) fuzz urutan call dalam satu transaksi (handler memanggil fungsi penulis/pembaca slot dalam urutan acak, invariant: otorisasi tidak pernah berlaku dua kali); (b) plugin delegatecall jahat mencoba `tstore(LOCK,0)` + re-enter; (c) dua fungsi berbeda yang menulis slot sama dengan nilai penyerang.

## Sumber

- zkLink Nova: Alphaday exploit analysis (slot tidak pernah di-reset, relayer publik, urutan dua claim) — https://alphaday.com/security/exploits/zklinknova-exploit-analysis · Threadlinqs TL-2026-8050 detection rules 11 Des 2026 — https://intel.threadlinqs.com/threat/TL-2026-8050 · SigIntZero (22,43 ETH + 11 ERC-20, gas < $3) — https://sigintzero.com/blog/zklink-nova-783k-transient-storage-root-forgery
- SIR.trading + pengukuran adopsi: Nexus Trinity, Transient Storage in the Wild (Jul 2026; 241/1.756 hook v4, Dedaub Okt 2024 ~250 kontrak) — https://nexustrinity.io/research/transient-storage-in-the-wild
- Aliasing & lock poisoning via delegatecall: https://skillmd.com/skills/apegurus/transient-storage-aliasing
- Hylo (analog stale-state): The Block 12 Des 2026 — https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033
- Konteks lokal: bug-hunting-basics.md §2.7 (Cancun), bug-hunting-reentrancy.md (shared lock), bug-hunting-bridge-crosschain.md (zkLink), riset-2026-12-12.md §DeFi.
