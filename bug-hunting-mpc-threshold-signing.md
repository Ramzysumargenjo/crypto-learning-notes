# Deep-Dive: MPC / Threshold Signing & Signing Policy — Saat Tanda Tangan Valid Adalah Serangannya

**Tanggal:** 16 Des 2026 · **Konteks:** lanjutan rencana 4 minggu di `bug-hunting-basics.md`. Topik sebelumnya: nonce (15 Des). Kelas ini belum ada deep-dive-nya: multisig sudah disinggung di access-control/supply-chain, tapi permukaan MPC/TSS + policy engine belum dibedah sebagai kelas audit sendiri.

## 1. Kenapa kelas ini mahal

Kerugian terbesar 2024–2026 bukan dari bug kontrak, tapi dari jalur penandatanganan: Bybit ~$1,46 Miliar (Feb 2025), WazirX ~$235 jt (Jul 2024), Radiant ~$50 jt (Okt 2024), Chainflip $4,86 jt (Nov 2026, tanda tangan FROST valid dari kunci agregat 150 validator). Pola bersama: **kriptografi benar, tanda tangan sah, dana tetap hilang.** Yang jatuh adalah salah satu dari tiga lapis:

1. **Protokol/implementasi threshold** — share bocor lewat cacat zero-knowledge proof (kelas BitForge/TSSHOCK).
2. **Policy engine** — siapa/apa yang boleh meminta tanda tangan, batas nilai, allowlist tujuan. Backend yang dikuasai penyerang tidak bisa mencuri kunci (tidak ada kunci utuh), tapi bisa *meminta cluster menandatangani* selama ia memegang box-nya.
3. **Kanal verifikasi manusia** — signer menyetujui apa yang ditampilkan layar yang sudah diracuni (blind signing). Hardware wallet melindungi kunci, bukan keputusan.

Audit yang hanya membaca kontrak penerima tanda tangan buta terhadap ketiganya. Sebaliknya, temuan di kelas ini sering tidak butuh PoC Foundry — buktinya adalah konfigurasi, alur approval, dan blast radius terukur.

## 2. Dua arsitektur yang sering tertukar

| | Multisig on-chain (Safe dll) | MPC/TSS off-chain |
|---|---|---|
| Kunci | n kunci utuh terpisah, threshold dicek kontrak | 1 kunci logis, share di n node, kunci utuh tidak pernah ada |
| Jejak on-chain | Setiap signer terlihat | Satu tanda tangan biasa, signer tidak terlihat |
| Yang diaudit | Kontrak + daftar owner + threshold | Library protokol + node + policy engine + API peminta |
| Kegagalan khas | UI spoofing, threshold terlalu rendah, upgrade payload | ZKP cacat → share extraction, policy bypass, API key bocor = signing oracle |
| Rotasi | Ganti owner on-chain (terlihat) | Share refresh tanpa ganti alamat (tidak terlihat) |

Keduanya runtuh oleh serangan yang sama di lapis 3: payload yang ditandatangani ≠ payload yang ditampilkan.

## 3. Pola kerentanan konkret

### 3.1 Signing oracle: API yang bisa meminta tanda tangan apa pun
```python
# RENTAN: backend memegang kredensial API ke cluster MPC dan
# meneruskan digest apa pun yang diminta pemanggil internal.
@app.post("/sign")
def sign(req):
    digest = hash_tx(req.to, req.value, req.data)   # tanpa policy check
    return mpc_cluster.sign(digest)                  # cluster percaya backend
```
Satu SSRF/RCE/API-key bocor di backend = seluruh treasury bisa ditandatangani keluar, meski kunci tidak pernah bocor. Ini kegagalan desain, bukan bug kripto.
```python
# AMAN: policy dievaluasi di sisi cluster/policy engine terpisah,
# bukan di backend peminta. Backend yang jatuh tidak bisa melonggarkan aturan.
policy = PolicyEngine(
    allowlist_destinations={TREASURY, WHITELISTED_VAULT},
    max_value_per_tx=..., max_value_per_day=...,
    allowed_selectors={transfer, withdraw},   # upgrade/transferOwnership DITOLAK
    quorum_above_value=(threshold=3, above=...),
)
# cluster menolak menandatangani digest yang tidak lolos policy,
# dan policy itu sendiri hanya bisa diubah lewat quorum + timelock.
```
Aturan audit: **policy adalah objek privileged.** Siapa bisa mengubah allowlist/limit/quorum, lewat jalur apa, dengan jeda berapa? Whitelist tujuan saja tidak cukup — WazirX punya whitelist, yang ditandatangani adalah payload pengambilalihan kontrol wallet, bukan transfer ke alamat asing. Policy wajib membatasi *jenis operasi* (selector/fungsi), bukan hanya tujuan.

### 3.2 Blind signing / UI spoofing
Signer melihat "transfer rutin" di UI; calldata sebenarnya `upgradeToAndCall` / `transferOwnership`. Hardware wallet menampilkan raw calldata yang tidak dibaca manusia. Pertahanan bukan "signer lebih hati-hati", tapi kanal verifikasi kedua yang independen dari UI yang sama:
- Simulasi transaksi (Tenderly dll) yang dijalankan dari mesin/jalur berbeda, hasil state-diff dibandingkan dengan maksud yang dinyatakan.
- Clear signing: device menampilkan fungsi + parameter terdekode dari registry tepercaya, bukan hex.
- Hash payload diumumkan lewat kanal terpisah (mis. signer kedua membaca hash dari explorer) sebelum quorum tercapai.
- Timelock pada operasi kontrol (upgrade, ganti owner, ganti policy) — memberi jendela deteksi sebelum eksekusi. Radiant/Drift sama-sama timelock-nol pada jalur yang jatuh.

### 3.3 Threshold terlalu rendah untuk nilai yang dijaga
Radiant: 3-of-11 menjaga ~$300 jt TVL; kompromi 3 device cukup. Threshold harus diskalakan ke blast radius: nilai yang bisa digerakkan satu quorum vs biaya mengompromikan t signer. Cek juga korelasi signer: 11 signer yang semuanya karyawan satu tim, satu OS, satu kanal komunikasi = satu titik kegagalan sosial, bukan 11 independen.

### 3.4 Cacat implementasi threshold ECDSA (kelas BitForge)
GG18/GG20 memakai Paillier + zero-knowledge proof. Implementasi yang melewatkan/memverifikasi longgar proof tertentu memungkinkan signer jahat mengekstrak share pihak lain:
- **BitForge (CVE-2023-33241, diungkap Fireblocks Agu 2023):** proof biprimality modulus Paillier yang hilang → modulus jahat `N = pq, q = 2p+1` → ekstraksi kunci dalam 16 s.d. ~1 miliar sesi tanda tangan tergantung implementasi; >15 provider terdampak. Syarat: penyerang adalah *partisipan* signing, bukan orang luar.
- **TSSHOCK (Verichains, 2023):** kelas serupa di GG18/GG20/CGGMP21 lewat proof yang diterima tanpa verifikasi penuh.
- **FROST DKG wrong-degree polynomial (Trail of Bits):** banyak implementasi tidak memvalidasi panjang vektor commitment harus tepat `t+1`; polynomial derajat lebih tinggi membuat kunci tidak bisa direkonstruksi (DoS/kehilangan dana) — ditemukan di 10 implementasi termasuk varian FROST dan library GG18/GG20.
- MtA tanpa cek discrete-log relation, hash encoding ambigu, broadcast channel yang tidak konsisten antar-partisipan (kirim vektor beda ke tiap party, semua cek lolos) — katalog Hexens "9 Real-World Bugs".

Aturan audit: nama protokol ("kami pakai GG20/FROST") bukan jaminan. Yang menentukan: library + versi eksak, apakah semua ZKP diimplementasikan *dan diverifikasi*, hasil audit kriptografi independen, dan perilaku saat sesi abort (party yang berulang kali menyebabkan abort harus teridentifikasi dan diblokir — abort bisa jadi bagian serangan ekstraksi).

### 3.5 Konfigurasi threshold yang salah baca
Di library gaya `tss-lib`, parameter `threshold` adalah derajat polynomial `t`, jumlah signer yang dibutuhkan `t+1`. Konfigurasi `threshold: 2` untuk maksud "2-of-3" sebenarnya 3-of-3 (DoS saat satu node mati); sebaliknya salah baca arah lain menurunkan quorum diam-diam. Cek konfigurasi produksi terhadap dokumentasi library-nya, bukan terhadap maksud tim.

### 3.6 Kontrak penerima tanda tangan threshold
Sisi on-chain tetap dalam scope audit kontrak:
```solidity
// RENTAN: signer set bisa diganti oleh satu kunci admin tanpa timelock,
// dan threshold bisa diturunkan ke 1 dalam transaksi yang sama.
function setSigners(address[] calldata s, uint256 t) external onlyAdmin { ... }

// AMAN: perubahan signer set/threshold = operasi kontrol:
// quorum saat ini + timelock + event publik + threshold minimum yang
// tidak bisa diturunkan di bawah lantai yang dikodekan.
```
Cek juga: verifikasi signature menolak high-s dan `address(0)`, pesan terikat domain (chainId + kontrak + nonce + deadline) agar tanda tangan bridge tidak bisa di-replay di konteks lain — ini menyambung deep-dive signature-permit.

### 3.7 Anomali sequence sebagai deteksi
Chainflip (21 Nov 2026, $4,86 jt): tanda tangan FROST valid, tapi nonce transaksi penyerang 39 digit vs nonce normal ~315.000; dari 299.677 tanda tangan Vault sejak 2023 hanya satu yang keluar hitungan. Monitor off-chain yang membandingkan nonce/sequence signing terhadap hitungan berjalan bisa menangkap penyalahgunaan jalur signing dalam menit. Audit: apakah ada monitoring atas *permintaan* tanda tangan (siapa meminta, operasi apa, nilai berapa, sequence wajar atau tidak), bukan hanya atas saldo?

## 4. Checklist audit

**Policy & jalur permintaan**
- [ ] Siapa/apa yang bisa meminta tanda tangan? Kredensial API terpisah per peminta, bisa dicabut satu-satu?
- [ ] Policy dievaluasi di mana — backend peminta (buruk) atau policy engine/cluster terpisah (baik)?
- [ ] Policy membatasi jenis operasi (selector), bukan hanya alamat tujuan?
- [ ] Limit per-transaksi + per-hari + circuit breaker pengeluaran ada dan teruji?
- [ ] Perubahan policy/allowlist/quorum butuh quorum + timelock? Event publik?

**Signer & verifikasi manusia**
- [ ] Threshold diskalakan ke nilai yang dijaga? Signer benar-benar independen (organisasi, OS, lokasi, kanal)?
- [ ] Clear signing / simulasi independen wajib untuk operasi kontrol? Blind signing mati untuk nilai besar?
- [ ] Hash payload diverifikasi lewat kanal kedua sebelum quorum?
- [ ] Timelock nonzero pada upgrade/ganti owner/ganti policy?

**Protokol & implementasi**
- [ ] Protokol + library + versi eksak diketahui; semua ZKP diverifikasi (kelas BitForge/TSSHOCK)?
- [ ] DKG memvalidasi panjang commitment = t+1 (FROST)? Broadcast channel konsisten?
- [ ] Parameter threshold dibaca benar (t vs t+1) di konfigurasi produksi?
- [ ] Sesi abort dicatat, party penyebab abort berulang diblokir?
- [ ] Share refresh/rotasi teruji tanpa ganti alamat? Backup share terenkripsi, terpisah dari node?
- [ ] Komunikasi antar-node terautentikasi + terenkripsi; node signing tidak terekspos internet?

**Deteksi**
- [ ] Monitoring permintaan signing + anomali sequence/nonce + alert nilai/operasi tak biasa?
- [ ] Runbook rotasi kunci/share saat satu signer/node dicurigai, sudah dilatih?

## 5. Contoh hack nyata

1. **WazirX, 18 Jul 2024, ~$234,9 jt.** Safe multisig 4-of-6 (3 signer WazirX via Ledger + 1 Liminal) dengan whitelist tujuan. Payload yang ditandatangani berbeda dari yang ditampilkan interface: bukan transfer, tapi pengambilalihan kontrol wallet lewat upgrade implementation. Whitelist tidak menolong karena yang diubah adalah *siapa yang mengontrol*, bukan *ke mana dana pergi*. WazirX dan Liminal saling menyalahkan soal di mana payload diganti; pelajaran auditnya sama: tidak ada kanal verifikasi independen antara tampilan dan calldata.
2. **Radiant Capital, 16 Okt 2024, ~$50 jt.** Multisig 3-of-11 untuk upgrade protokol, TVL ~$300 jt. Malware (UNC4736/Lazarus, via ZIP "PDF" dari mantan kontraktor palsu) menginfeksi device 3 signer selama berminggu-minggu, memanipulasi tampilan Safe/hardware wallet sehingga upgrade jahat terlihat seperti operasi governance rutin; simulasi Tenderly pun dilewati karena jalur tampilannya yang diracuni. Tiga tanda tangan sah → pool ownership diganti → drain Arbitrum + BSC dalam blok yang sama. Akar: threshold rendah relatif nilai, signer tidak independen secara praktis, timelock nol, verifikasi bergantung pada UI yang sama.
3. **Bybit, Feb 2025, ~$1,46 Miliar.** Frontend Safe yang dilihat signer diracuni lewat mesin developer; signer menyetujui transaksi yang tampil sebagai transfer rutin, calldata sebenarnya mengganti logika wallet. Kasus terbesar kelas ini dan bukti bahwa skala tidak memperbaiki lapis 3 — yang memperbaikinya hanya verifikasi independen + timelock operasi kontrol.
4. **Chainflip, 21 Nov 2026, $4,86 jt.** Bukan multisig: satu `transferBatch` menguras Ethereum Vault dengan tanda tangan FROST yang valid dari kunci agregat 150 validator, dana ke Tornado Cash <10 menit, kunci diganti 1 jam 42 menit kemudian, penyebab pemakaian kunci belum dijelaskan. Sinyal yang terlewat: nonce 39 digit di luar sequence. Pelajaran: audit skema signing (siapa bisa memicu signing, validasi sequence, rotasi) setara pentingnya dengan audit kontrak; tanda tangan valid ≠ aman.

## 6. Cara menulis temuan kelas ini

- Dampak diukur sebagai blast radius satu quorum/satu kredensial: "satu API key backend yang bocor dapat meminta tanda tangan transfer hingga $X/hari tanpa persetujuan manusia" — angka, bukan "sentralisasi berisiko".
- Pisahkan yang teramati (konfigurasi, threshold, tidak ada timelock, policy di backend) dari dugaan (siapa akan menyerang). Konfigurasi adalah fakta; tidak butuh PoC exploit.
- Rekomendasi konkret dan berurutan: pisahkan policy engine dari peminta → batasi selector → timelock operasi kontrol → clear signing/simulasi independen → naikkan threshold/skala ke nilai → monitoring sequence.
- Waspada duplikat: "admin bisa upgrade" generik sudah diketahui semua orang. Temuan yang dibayar adalah jalur spesifik yang membuat quorum/policy bisa dilewati *tanpa* mengompromikan threshold penuh.

## Sumber

- Hexens, MPC & Threshold Signature Attacks Part 1 (9 bug nyata: FROST wrong-degree, MtA, BitGo missing proof, small Paillier): https://hexens.io/blog/mpc-attacks-p1
- NHI Mgmt Group, MPC Wallet and Threshold Signing Security Guide (27 Okt 2026; BitForge, policy engine, Bybit): https://nhimg.org/mpc-wallet-security-guide
- SmartContractAudit, MPC and Threshold Signature Security in Crypto Custody 2026 (GG18/GG20, FROST, Bybit $1,46 Miliar): https://www.smartcontractaudit.com/guides/mpc-threshold-signature-security-2026
- Radiant Capital (16 Okt 2024, ~$50 jt, 3-of-11, malware signer): https://atthacked.com/incidents/radiant-capital/
- WazirX (18 Jul 2024, ~$234,9 jt, payload mismatch, whitelist tidak cukup): https://atthacked.com/incidents/wazirx/
- WazirX ringkasan kontrol (6 signer, whitelist, dua versi forensik): https://guardian.security/blog/wazirx-hack-explained/
- Chainflip: dicatat di `bug-hunting-basics.md` §1.14 (update 22 Nov 2026) — tanda tangan FROST valid, nonce 39 digit, $4,86 jt.
