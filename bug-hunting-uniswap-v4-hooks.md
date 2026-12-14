# Deep-Dive Bug Hunting: Uniswap v4 Hooks

**Tanggal:** 14 Des 2026 · **Kenapa topik ini:** semua kelas dasar sudah ada deep-dive-nya (reentrancy, oracle, ERC-4626, proxy, signature, transient storage, dll). Hooks adalah permukaan serangan terbesar yang belum dibedah — dan dua exploit nyata terbesar di ekosistem v4 (Cork ~$11–12 jt, Bunni ~$8,4 jt, keduanya 2025) datang dari hook, bukan dari core.

## 1. Arsitektur dalam 60 detik

Uniswap v4 (live 31 Jan 2025) mengganti satu kontrak per pool (v3) dengan **singleton `PoolManager`**: semua pool, semua token, satu kontrak. Operasi berjalan dalam pola **flash accounting**:

1. Pemanggil memanggil `poolManager.unlock(data)`.
2. PoolManager memanggil balik `unlockCallback(data)` milik pemanggil.
3. Di dalam callback, pemanggil melakukan swap/add/remove liquidity. Setiap operasi hanya mencatat **delta** (utang/piutang per mata uang) di transient storage — token belum bergerak.
4. Sebelum `unlock` selesai, semua delta harus net **nol**: pemanggil `settle()` (bayar utang) dan/atau `take()` (ambil piutang, bisa sebagai ERC-6909 claim). `NonzeroDeltaCount != 0` di akhir = revert.

**Hook** adalah kontrak eksternal yang dipasang per pool saat `initialize`. PoolManager memanggilnya di titik-titik tetap: `beforeInitialize/afterInitialize`, `beforeAddLiquidity/afterAddLiquidity`, `beforeRemoveLiquidity/afterRemoveLiquidity`, `beforeSwap/afterSwap`, `beforeDonate/afterDonate`. Hook yang mengembalikan delta (`beforeSwapReturnsDelta`, `afterSwapReturnsDelta`, dll) boleh **mengubah jumlah yang dieksekusi dan mengambil/menambah token** dari aliran swap.

Dua fakta yang menentukan seluruh permukaan serangan:

- **Izin hook dikodekan di alamatnya.** 14 bit terendah alamat hook = flag callback mana yang aktif; deployer me-mining alamat via CREATE2 sampai bit-nya cocok. Alamat membuktikan izin, **bukan** membuktikan kode hook aman atau jujur.
- **Core diaudit 9 firma + bounty $15,5 jt; hook tidak.** Siapa pun bisa deploy hook. Pool dengan hook jahat/cacat tetap terlihat seperti pool Uniswap biasa di UI/aggregator.

## 2. Tujuh pola kegagalan (Trail of Bits, dari puluhan temuan audit + exploit nyata)

### 2.1 Callback tanpa cek pemanggil — Cork
Hook mengasumsikan hanya PoolManager yang memanggilnya. Padahal fungsi callback adalah `external` biasa: **siapa pun bisa memanggil langsung** dengan `PoolKey`, `sender`, dan `hookData` karangan.

```solidity
// RENTAN: tidak ada cek msg.sender, tidak ada allowlist pool
function beforeSwap(address sender, PoolKey calldata key,
    SwapParams calldata params, bytes calldata hookData)
    external returns (bytes4, BeforeSwapDelta, uint24)
{
    // mencatat deposit/kredit berdasarkan hookData yang dipercaya begitu saja
    deposits[abi.decode(hookData, (address))] += uint256(-params.amountSpecified);
    return (this.beforeSwap.selector, toBeforeSwapDelta(0, 0), 0);
}

// AMAN: BaseHook (v4-periphery) memaksa onlyPoolManager di semua callback
contract MyHook is BaseHook {
    function _beforeSwap(address sender, PoolKey calldata key,
        SwapParams calldata params, bytes calldata hookData)
        internal override returns (bytes4, BeforeSwapDelta, uint24)
    { /* hanya tercapai via PoolManager */ }
}
```

**Cork Protocol, 28 Mei 2025, ~$11–12 jt wstETH.** `beforeSwap` hook Cork tidak mengecek pemanggil dan tidak punya allowlist pool. Penyerang memanggil hook langsung dengan pool ID karangan + `hookData` rekayasa → hook mengkreditkan deposit yang tidak pernah terjadi → token dicetak dari udara → ditukar jadi wstETH asli lewat kelemahan kedua (rasio harga yang bisa dimanipulasi dekat expiry). Empat firma mengaudit Cork; tiga tidak mencakup kontrak hook. **Kode paling berisiko dapat perhatian paling sedikit — cek scope audit sebelum percaya label "audited".**

### 2.2 Akuntansi kustom bocor lewat rounding — Bunni
Hook yang menyimpan buku sendiri (idle balance, share, rehypothecation) bisa salah hitung sementara PoolManager tetap puas: semua delta net nol, transaksi settle bersih, tapi buku internal hook menggelembung/menyusut ke arah penyerang.

```solidity
// RENTAN: rounding menguntungkan penarik; diulang 44x jadi drain
uint256 idleOut = shares * idleBalance / totalShares; // floor di tempat yang salah
idleBalance -= idleOut; // idle menyusut lebih cepat dari share yang dibakar

// AMAN: rounding selalu melawan pengguna, memihak protokol (mulDiv + Rounding.Ceil
// saat mengurangi aset protokol), dan invariant: totalShares * harga <= aset nyata
```

**Bunni v2, 2 Sep 2025, ~$8,4 jt.** AMM berbasis hook dengan rebalancing + rehypothecation. Update idle-balance saat withdraw rounding ke arah yang melebih-lebihkan idle. Penyerang (flash loan) menekan saldo aktif satu token sampai 28 wei, lalu 44 withdraw kecil menyeretnya ke 4 wei sambil membakar share jauh lebih sedikit dari nilai yang diambil. Tidak ada access control yang jebol — **bukunya saja yang salah**, dan PoolManager tidak peduli.

### 2.3 Percaya pool yang tidak divalidasi
Hook yang melayani banyak pool tapi tidak memvalidasi `PoolKey` (currencies, fee, tickSpacing, hook address = dirinya) bisa dipanggil lewat pool palsu yang dibuat penyerang dengan token karangan berharga nol, lalu logika hook (kredit, fee, reward) berjalan seolah pool asli. Fix: allowlist `PoolId` saat initialize, tolak callback untuk pool di luar daftar; jangan pernah menilai token dari `key.currency` tanpa cek identitasnya.

### 2.4 Delta return sebagai alat curang (hook jahat, bukan hook cacat)
Hook dengan izin `afterSwapReturnsDelta` bisa memotong sebagian output swap sebelum settle — "hidden tax". Analisis 0x Protocol (Sep, dikutip Beosin): dari 84.163 hook v4 di 6 chain, hanya 19,4% dinilai aman, 54,2% malicious, 26,4% suspected. Varian: fee diskriminatif per alamat (deployer bebas fee), perilaku berubah saat harga menyentuh threshold, blokir remove-liquidity, gas griefing di callback. **Untuk hunter: hook adalah pihak tepercaya di dalam pool. Audit hook seperti mengaudit protokolnya, dan untuk user: pool v4 tanpa hook terverifikasi = jangan sentuh.**

### 2.5 Timing callback yang salah
Logika yang membaca harga/saldo di `beforeSwap` tapi mengasumsikan keadaan `afterSwap` (atau sebaliknya) membaca state basi. Harga spot di dalam callback juga bisa sudah digerakkan transaksi yang sama (flash loan + swap besar sebelum callback berikutnya). Hook yang menetapkan fee/oracle dari spot price pool-nya sendiri = oracle manipulation klasik dengan baju baru.

### 2.6 Permission bit tidak cocok dengan implementasi
Flag di alamat menjanjikan callback tertentu; implementasi yang tidak mengembalikan selector yang benar, atau hook yang di-upgrade (proxy) sehingga perilakunya berubah setelah pool dibuat, mematahkan asumsi PoolManager dan LP. Hook upgradeable = admin bisa mengubah aturan pool yang sudah berisi dana LP — temuan centralization yang sah. Cek: hook immutable atau proxy? Siapa adminnya? Bit alamat cocok dengan fungsi yang benar-benar ada?

### 2.7 Hook revert = pool lumpuh (DoS)
Callback yang revert memblokir operasi pool. Hook yang bisa dibuat revert oleh penyerang (state yang bisa diracuni, external call ke kontrak yang bisa pause, loop tak terbatas) mengunci likuiditas LP — terutama `beforeRemoveLiquidity` yang revert = dana LP terkunci permanen. Uji: bisakah pihak ketiga membuat remove-liquidity selalu revert dengan biaya kecil?

### Bonus: reentrancy di dalam unlock
Selama `unlockCallback`, PoolManager dalam keadaan terbuka. Hook (atau pemanggil) yang memanggil kontrak eksternal tak tepercaya di tengah callback memberi kontrak itu kesempatan reenter ke PoolManager/hook dengan delta yang belum settle. Transient storage (deep-dive 13 Des) membuat state antar-call dalam satu transaksi saling terlihat — invariant harus berlaku di **setiap** titik callback, bukan hanya di akhir transaksi.

## 3. Checklist audit hook

- [ ] Semua callback `onlyPoolManager`? (BaseHook atau cek manual `msg.sender == poolManager`) — panggil langsung dari EOA di test, harus revert.
- [ ] Allowlist pool: callback menolak `PoolId` di luar daftar? `hookData` tidak dipercaya untuk identitas/jumlah (sender asli dari parameter PoolManager, bukan decode hookData)?
- [ ] Setiap return delta: dari mana tokennya? Hook tidak bisa mengkreditkan lebih dari yang benar-benar ia terima/settle. Invariant: aset nyata hook ≥ total kredit internal, di semua titik.
- [ ] Rounding selalu memihak protokol; uji withdraw kecil berulang (44x ala Bunni) + saldo mendekati nol (28 wei) dengan fuzzing.
- [ ] Harga/fee dari spot pool sendiri? Bisa digerakkan dalam satu transaksi (flash loan) sebelum callback membaca?
- [ ] External call di callback: ke siapa, bisa reenter/revert? Remove-liquidity tetap jalan kalau kontrak eksternal itu pause/mati?
- [ ] Hook upgradeable? Admin/timelock? Bit izin alamat = implementasi? `initialize` pool dengan hook ini: siapa yang boleh, parameter apa yang dikunci?
- [ ] Fee dinamis: batas atas fee override, siapa yang bisa mengubah, seberapa cepat?
- [ ] Donate path: `donate()` + hook accounting — donasi menggelembungkan kredit siapa? (kelas Venus/Hylo)
- [ ] Scope audit pihak ketiga mencakup hook atau hanya core/integrasi? (pelajaran Cork)

## 4. Bukti wajib di fork (Foundry)

1. Panggil tiap callback langsung dari alamat acak → harus revert.
2. Buat pool palsu (token karangan) memakai hook target → callback harus menolak / tidak memberi kredit.
3. Fuzz urutan swap/add/remove kecil-kecil (termasuk 1 wei) → invariant aset ≥ kredit tidak pernah jebol; tidak ada profit tanpa input.
4. Flash loan: gerakkan harga pool, panggil jalur fee/oracle hook dalam transaksi yang sama → tidak ada ekstraksi.
5. Racuni state hook (donasi, swap ekstrem) → remove-liquidity LP jujur tetap berhasil.

## 5. Pelajaran untuk garapan

- Target audit berikutnya yang memakai v4: **mulai dari hook, bukan dari core.** Core sudah diaudit 9x; hook adalah kode baru yang sering di luar scope audit protokolnya sendiri.
- Di bounty Immunefi, pool/hook v4 baru = permukaan segar dengan pola kegagalan yang sudah terpetakan (7 pola di atas). Satu temuan callback-tanpa-cek atau rounding-leak adalah High/Critical yang bisa dibuktikan deterministik di fork.
- Untuk vetting garapan DeFi: pool v4 dengan hook tak terverifikasi/upgradeable = risiko setara admin key. Jangan parkir dana (testnet pun catat) tanpa cek hook.

## Sumber

- Trail of Bits via Cyfar — tujuh pola kegagalan hook, Cork ~$12 jt, Bunni $8,4 jt, BaseHook/SafeCallback: https://cyfar.ca/posts/building-secure-uniswap-v4-hooks
- DEV/PandaSecurity — arsitektur PoolManager/flash accounting, Cork 28 Mei 2025 (4 auditor, 3 tidak cover hook), Bunni 2 Sep 2025 (28 wei → 44 withdraw): https://dev.to/pandasecurity/uniswap-v4-hooks-how-they-work-and-where-they-break-44ae
- Beosin — vektor serangan hook, hidden tax via afterSwapReturnsDelta, statistik 0x Protocol 84.163 hook (19,4% aman): https://beosin.com/resources/security-research--uniswap-v4-hook-attack-vectors-analysis-and-detection-methods
- Basics: ~/workspace/crypto/bug-hunting-basics.md §1.1–1.14; transient storage: ~/workspace/crypto/bug-hunting-transient-storage.md
