# Deep-Dive: Korupsi Memori Router & Approval Basi — Saat Kontrak Legacy Menguras Wallet

**Tanggal:** 25 Des 2026 · **Konteks:** topik berikutnya yang belum ada deep-dive-nya (intent/solver 23 Des, emergency/rescue+beacon 22 Des). Dipicu dua insiden Desember 2026: Butter Network Router V3.0 (24 Des, >$4 jt) dan PoolTogether Pod (15 Des, ~$165 rb). Keduanya bukan bug logika bisnis — keduanya **otoritas lama yang tidak pernah dicabut**: approval ERC-20 ke kontrak legacy, dan admin key proxy legacy. Catatan: ini materi belajar.

## 1. Pola inti: check-then-corrupt-then-call

Router/aggregator yang aman di atas kertas biasanya punya tiga lapis: whitelist target, blacklist selector berbahaya (`transferFrom`, `approve`), lalu eksekusi call yang sudah dicek. Kegagalan Butter: **yang dieksekusi bukan yang dicek**, karena memori tempat target+calldata disimpan bisa ditimpa di antara cek dan call.

```solidity
// RENTAN (pola Butter swapAndCall/_callBack, disederhanakan):
function _callBack(CallParam calldata p, uint256 amount) internal {
    require(p.offset > 35);                 // hanya batas BAWAH, tidak ada batas atas
    bytes memory payload = p.data;
    require(whitelist[p.target]);           // cek 1: target lolos
    require(selectorOf(payload) != TRANSFER_FROM); // cek 2: selector lolos
    assembly { mstore(add(payload, p.offset), amount) } // offset raksasa -> wrap-around
    // ...approve token (token palsu mengembalikan returndata raksasa
    //    yang menimpa memori payload yang sudah dicek)...
    (bool ok, ) = p.target.call(payload);    // yang jalan: target+calldata hasil timpaan
    require(ok);
}
```

Mekanisme persisnya (Defimon/SlowMist/GoPlus, 24 Des; belum dikonfirmasi resmi Butter):
1. `offset` dikontrol penyerang, hanya dicek `> 35`. Nilai sangat besar membuat `add(payload, offset)` wrap-around dan `mstore` menulis ke slot **free memory pointer** Solidity (0x40).
2. Whitelist + blacklist memeriksa call yang jinak (mis. ke 1inch) → lolos.
3. Router meminta approval ke token palsu penyerang; returndata token itu ditulis ke memori yang free-pointer-nya sudah dirusak → menimpa target dan payload yang barusan dicek.
4. Call terakhir menjalankan `transferFrom(victim, attacker, amount)` pada token asli, memakai approval lama korban ke router. Tidak ada cek kedua.

Pelajaran pola: **setiap penulisan memori dengan offset dari user adalah primitif korupsi**, dan **setiap external call di antara cek dan eksekusi adalah kesempatan menimpa yang sudah dicek**. Assembly `mstore`/`calldatacopy`/`returndatacopy` dengan panjang/offset tak terbatas = kelas bug tersendiri, bukan detail implementasi.

## 2. Vulnerable vs fixed

```solidity
// FIXED: batas atas eksplisit + payload immutable sesudah cek + tidak ada call di tengah
function _callBack(CallParam calldata p, uint256 amount) internal {
    bytes memory payload = p.data;
    require(p.offset >= 36 && p.offset + 32 <= payload.length, "offset OOB");
    require(whitelist[p.target], "target");
    require(selectorOf(payload) != TRANSFER_FROM, "selector");
    assembly { mstore(add(payload, p.offset), amount) }
    // approval token dilakukan SEBELUM payload dibangun/dicek, atau di fungsi terpisah;
    // sesudah cek, satu-satunya external call adalah call yang dicek itu sendiri.
    (bool ok, ) = p.target.call(payload);
    require(ok);
}
```

Aturan perbaikan yang lebih umum dari satu baris:
- **Batas dua arah untuk semua offset/panjang dari calldata**, termasuk cek overflow pada `offset + 32` (pakai aritmetika checked Solidity, bukan assembly mentah, untuk validasinya).
- **Cek terakhir sebelum call, tanpa external call di antaranya.** Kalau harus ada call lain (approve, callback), ulangi whitelist+selector check sesudahnya, di atas byte yang benar-benar akan dikirim.
- **Jangan biarkan returndata kontrak tak tepercaya menulis ke buffer yang sama** dengan payload yang sudah divalidasi; batasi `returndatasize` yang disalin.
- **Approval bukan fitur permanen:** router seharusnya menarik tepat sejumlah swap (atau pakai Permit2 dengan allowance berbatas waktu/jumlah), dan protokol wajib punya jalur pause/revoke massal untuk versi legacy. Butter V3.0 tidak upgradeable dan tidak punya pause global — mitigasi satu-satunya adalah tiap user revoke sendiri, per chain.

## 3. Checklist audit router/aggregator/legacy

- [ ] Semua `assembly` block: `mstore`, `mstore8`, `calldatacopy`, `returndatacopy`, `extcodecopy` — offset & panjangnya dari siapa, batas atasnya di mana, wrap-around mungkin?
- [ ] Urutan persis: bangun payload → cek whitelist/selector → external call apa pun → eksekusi. Ada call di antara cek dan eksekusi? Returndata-nya bisa menimpa apa?
- [ ] Selector blacklist cukup? `transferFrom` diblokir, tapi `approve`, `increaseAllowance`, `permit`, `setApprovalForAll`, multicall/batch yang membungkusnya?
- [ ] Siapa yang bisa memanggil fungsi swap/call dengan parameter bebas — harus pemilik dana, atau siapa pun atas approval orang lain? (Butter: siapa pun, atas approval siapa pun.)
- [ ] Inventaris versi legacy: kontrak lama mana yang masih memegang approval user / masih upgradeable / masih punya admin key hidup? Alamat sama di berapa chain?
- [ ] Admin/ProxyAdmin legacy: satu EOA lama atau multisig+timelock? Admin sudah di-renounce untuk deployment yang ditinggalkan?
- [ ] Jalur darurat: pause global ada? Siapa yang bisa memicu, seberapa cepat, teruji?
- [ ] Fix di versi baru sudah di-backport/diumumkan untuk versi lama, atau user lama dibiarkan? (Butter: batas offset ditambah 26 Mar 2026 di dua file baru, router lama tidak disentuh.)

## 4. Contoh nyata 2024–2026

1. **Butter Network Router V3.0 — 24 Des 2026, >$4 jt, ~2.306 wallet, 6 chain.** Akar di atas: offset tanpa batas atas → free memory pointer tertimpa → payload hasil cek diganti sesudah cek → `transferFrom` atas approval basi. Angka antar-tracker $2,8–4 jt+ (definisi hitung beda; final TIDAK DIKETAHUI). Router legacy, fix versi baru tidak di-backport, tidak ada pause. Sumber: OnchainBeat + GoPlus 24 Des 2026.
2. **PoolTogether Pod — 15 Des 2026, ~$165 rb, 478 wallet.** Bukan korupsi memori, tapi otoritas basi yang sama: deployer EOA 2019–2020 masih pemilik ProxyAdmin dua Pod proxy 2020. Autorisasi EIP-7702 mendelegasikan EOA itu ke Multicall3 (tanpa access control) → Pod di-upgrade ke Multicall3 → `transferFrom` atas approval USDC/DAI bertahun-tahun. ~$157 rb dari wallet + ~$8 rb dari Pod sendiri; ~1.460 approval ke 8 kontrak lama masih aktif sesudahnya (Revoke.cash). Cara kunci bocor TIDAK DIKETAHUI. Sumber: Panda Security/Revoke.cash/SlowMist via dev.to, 15–17 Des 2026.
3. **Onyx — 24 Des 2026, >6 Miliar XCN dipindahkan, ~$29,2 rb benar-benar keluar.** Kelas tetangga: fitur fee/royalty warisan (Hedera Token Service NFT fallback fee) yang bisa diset sebesar saldo kontrak korban lalu ditagihkan jaringan saat NFT dikirim ke kontrak itu. Yang menyelamatkan bukan kode kontrak, tapi bridge PoA yang bisa menahan payout (99,85% tertahan). Pelajaran audit: mekanisme fee/royalty native chain adalah permukaan transfer paksa — cek siapa yang bisa menyetel fee, batas atasnya, dan siapa yang ditagih. Akar masih preliminary, post-mortem belum terbit. Sumber: blog resmi Onyx + OnchainBeat 24 Des 2026.

## 5. Implikasi buat gate pribadi

- Target router/aggregator/bridge: CECK wajib mencakup **inventaris versi legacy + approval yang masih hidup**, bukan cuma kontrak produksi. Bug di versi lama yang masih memegang approval = impact nyata; bug di versi lama tanpa approval/saldo = $0.
- Klaim impact wajib tiga angka terpisah: bisa dipindahkan / tertahan mekanisme / benar-benar keluar (Onyx). PoC + kontrol tetap wajib; scope+exclusion+duplikat+fee/KYC dulu sebelum presentasi (gate keras 22 Des, tidak dilonggarkan).
- Untuk wallet sendiri: revoke approval router/bridge lama yang tidak dipakai, per chain. Disconnect wallet tidak mencabut allowance.

## Sumber

- OnchainBeat, Butter exploit 24 Des 2026: https://onchainbeat.com/news/2026/12/butter-network-exploit-drains-at-least-2-8m-from-wallets/
- GoPlus alert via Tree News, 24 Des 2026 15:15 UTC: https://tree.news/news/goplus-security-alert-cross-chain-aggregation-protocol-butternetworkio-has-been-g892vocp2l5b
- TheCryptoGuardian, Butter 24 Des 2026 (fix 26 Mar 2026 tidak menyentuh router lama): https://thecryptoguardian.com/crypto-incidents/butter-network-2026-12-24/
- Panda Security via dev.to, PoolTogether Pod EIP-7702, 15 Des 2026: https://dev.to/pandasecurity/pooltogether-pod-exploit-eip-7702-delegation-drains-165k-56m5
- Onyx resmi, Security Incident Update 24 Des 2026: https://blog.onyx.org/onyx-security-incident-update-7f59c1f23a5a?gi=540ff192b12f
- OnchainBeat, Onyx validator bug 24 Des 2026: https://onchainbeat.com/news/2026/12/upbit-halts-onyxcoin-transfers-after-6-5b-xcn-leaves-staking/
