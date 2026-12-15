# Bug Hunting Deep-Dive: Nonce — Reuse, Bias, dan Durable Nonce

**Tanggal:** 15 Des 2026 · **Posisi di rencana:** lanjutan sesudah Uniswap v4 hooks (13 Des); melengkapi signature-permit (27 Nov, soal replay di level kontrak) dengan sisi yang belum dibedah: nonce di level kriptografi dan di level transaksi. Dua insiden minggu ini yang memicu topik: Ledger nonce bias (11–13 Des) dan kolaps recovery Drift (14 Des), yang akar hack-nya durable nonce.

**Inti satu kalimat:** nonce adalah state rahasia/temporal yang kalau berulang, miring, atau tidak kedaluwarsa, mengubah signature yang sah menjadi kunci privat atau izin permanen — tanpa satu baris pun kode kontrak yang salah.

## 1. Tiga wajah kegagalan nonce

### 1.1 Reuse: dua signature, satu kunci privat (aljabar, bukan serangan)

ECDSA (secp256k1, dipakai BTC non-Taproot dan ETH): signer memilih nonce rahasia `k`, menghitung `r = x(k·G) mod n`, `s = k⁻¹(h + r·d) mod n`, dengan `d` kunci privat dan `h` hash pesan. Pasangan `(r, s)` publik.

Kalau `k` yang sama dipakai untuk dua pesan berbeda, `r` identik — terlihat siapa pun di chain — dan ada dua persamaan untuk dua unknown:

```
k = (z1 - z2) / (s1 - s2)  mod n
d = (s1·k - z1) / r        mod n
```

(Perhatikan varian tanda `s → -s` yang tetap valid; coba 4 kombinasi.) Tidak perlu lattice, tidak perlu side channel. Varian yang lebih licik: nonce yang sama dipakai **dua kunci berbeda** juga bisa diselesaikan sebagai sistem persamaan kalau cukup banyak signature terkumpul, dan nonce yang berhubungan secara afin (`k2 = a·k1 + b` dengan a,b diketahui/ditebak) sama fatalnya.

Penyebab reuse di dunia nyata bukan matematika, tapi engineering: RNG rusak/tidak ter-seed (Android SecureRandom 2013), nonce konstan yang dipilih manusia (`k = 123456`), nonce pendek yang disengaja demi signature lebih kecil dan fee lebih murah, dan kode signing di luar SDK resmi yang tidak memakai derivasi deterministik.

### 1.2 Bias: tidak pernah berulang, tetap bocor (Hidden Number Problem)

Kasus halus: `k` tidak pernah berulang, tapi distribusinya miring — misalnya beberapa bit teratas selalu nol karena sumber acak terpotong, atau timing komputasi membocorkan panjang bit `k`. Dari persamaan signature:

```
k = s⁻¹·h + s⁻¹·r·d  (mod n)   →   k = A + B·d (mod n)
```

dengan A, B publik. Kalau penyerang tahu `k` selalu di bawah bound `K << n`, setiap signature adalah satu instans Hidden Number Problem (Boneh–Venkatesan): `A + B·d mod n` mendarat di range kecil. Kumpulkan cukup banyak signature — kira-kira `m > 256 / (bit bocor per nonce)` — bangun lattice berdimensi m+2, jalankan LLL/BKZ, vektor terpendeknya memuat `d`. Di bawah ~4 bit bocor per signature, metode Fourier Bleichenbacher menoleransi bias jauh lebih kecil dengan sampel jauh lebih banyak.

Sumber bias yang pernah terbukti: reduksi modular naif (ambil 256 bit acak lalu `mod n`), generator deterministik cacat yang menghasilkan nilai lebih pendek dari order kurva (kasus PuTTY P-521: nonce 512 bit untuk kurva 521 bit, 9 bit teratas selalu nol, kunci pulih dari ~58 signature), dan side channel timing/cache (Minerva, LadderLeak, TPM-Fail).

### 1.3 Durable nonce: signature yang tidak kedaluwarsa (Solana)

Di Solana, transaksi normal membawa recent blockhash dan mati ~150 slot (~45 detik pada slot 300 ms). Durable nonce mengganti blockhash dengan nilai di nonce account (80 byte, milik system program): transaksi valid **tanpa batas waktu** sampai nonce di-advance. Instruksi pertama wajib `AdvanceNonceAccount`, ditandatangani nonce authority; sekali dieksekusi nonce maju sehingga byte yang sama tidak bisa jalan dua kali.

Fitur ini sah untuk offline/air-gapped signing dan approval flow panjang. Bahayanya: **momen otorisasi terpisah dari momen eksekusi.** Siapa pun yang memegang byte transaksi yang sudah ditandatangani memegang standing capability — dia yang memilih kapan transaksi mendarat, dalam konteks apa pun yang berlaku saat itu. Signer tidak bisa mencabut; satu-satunya pembatalan adalah nonce authority meng-advance nonce account, dan kebanyakan signer tidak memantau nonce account-nya. Fee rate juga terkunci di nilai saat nonce terakhir di-advance.

Ekuivalen EVM-nya bukan nonce akun (itu monoton dan memaksa urutan), tapi permit/signature tanpa deadline, approval `type(uint).max`, dan pre-signed transaction di multisig tanpa timelock — pola yang sama: izin yang tidak kedaluwarsa.

## 2. Kode rentan vs aman

### 2.1 Signing: RNG mentah vs deterministik

```python
# RENTAN: nonce dari RNG yang bisa gagal diam-diam
import random, hashlib
def sign_vuln(d, msg, n, G):
    k = random.randint(1, n - 1)          # PRNG tidak ter-seed / state berulang
    r = (k * G).x % n                      # -> k berulang -> r berulang -> d bocor
    s = pow(k, -1, n) * (hash_int(msg) + r * d) % n
    return r, s

# RENTAN HALUS: bias modular
def nonce_biased(n):
    k = int.from_bytes(os.urandom(32), "big") % n   # distribusi miring ke nilai kecil
    return k
```

```python
# AMAN: RFC 6979 — nonce deterministik dari kunci + pesan (HMAC-DRBG),
# dicampur entropi tambahan (hedged) supaya fault injection tidak memaksa reuse
def sign_safe(d, msg, n, G):
    k = rfc6979_generate_k(d, msg, extra_entropy=os.urandom(32))  # beda pesan -> beda k
    r = (k * G).x % n
    s = pow(k, -1, n) * (hash_int(msg) + r * d) % n
    if s > n // 2:
        s = n - s                          # low-s, anti malleability
    return r, s
```

Aturan: jangan pernah menulis derivasi nonce sendiri. Pakai library yang teruji (libsecp256k1, noble-curves) dengan RFC 6979 / BIP-340 synthetic nonce (hash kunci + aux randomness + pesan). Schnorr BIP-340 dan Ed25519 dirancang deterministik sejak awal — kelas bug ini terutama milik ECDSA dan implementasi Schnorr/EdDSA yang menyimpang dari spec.

### 2.2 Deteksi reuse di data publik (defensif / audit)

```python
# Scan signature publik: r yang sama dari kunci yang sama = kunci sudah bocor
from collections import defaultdict
seen = defaultdict(list)
for sig in signatures:                     # (pubkey, r, s, z)
    seen[(sig.pubkey, sig.r)].append(sig)
for (pubkey, r), group in seen.items():
    if len({g.z for g in group}) > 1:
        alert(pubkey, r)                   # dua pesan beda, nonce sama: rotasi kunci SEKARANG
```

Ini persis metode studi Liège (di bawah). Untuk protokol yang mengoperasikan signer sendiri (relayer, keeper, oracle signer, session key): jalankan scan ini atas signature-mu sendiri secara berkala; `r` pendek yang berulang adalah tanda nonce dipotong demi ukuran.

### 2.3 Multisig/governance: tolak standing capability

```text
# RENTAN (konfigurasi Drift): threshold 2-of-5, timelock 0
#   -> dua pre-signed durable-nonce tx = takeover atomik, tanpa jendela deteksi

# AMAN:
- timelock nonzero untuk aksi admin (threshold = siapa boleh, timelock = berapa lama
  pihak lain punya waktu menyadari)
- kebijakan signer: TOLAK transaksi yang instruksi pertamanya AdvanceNonceAccount
  kecuali flow-nya memang dirancang untuk itu dan tercatat
- alert on-chain: nonce account baru yang terikat signer, perubahan admin,
  proposal yang dieksekusi < timelock
- rotasi signer = audit nonce account lama; advance semua nonce yang pernah
  dibuat untuk signer yang keluar
- simulasi + decode penuh sebelum sign: yang ditandatangani adalah byte,
  bukan niat; blind signing durable-nonce = menandatangani cek kosong tanpa tanggal
```

## 3. Contoh nyata 2024–2026

### 3.1 Drift Protocol — 1 Apr 2026, ~$285–295 jt (durable nonce + social engineering)

Penyerang (diatribusikan Mandiant ke UNC6862, grup Korea Utara) menyamar sebagai firma trading selama ~6 bulan, lalu membuat dua dari lima signer Security Council (Squads multisig 2-of-5, **timelock nol**) menandatangani transaksi durable-nonce yang menyesatkan. Empat nonce account muncul 23 Mar; 27 Mar Drift migrasi council, penyerang menyesuaikan; 1 Apr 16:05:18 UTC dua transaksi pre-signed mendarat berselang satu detik: proposal pindah admin + approval kedua yang langsung mengeksekusi. Admin di tangan penyerang, aset asli ditarik melawan collateral palsu (token CarbonVote yang digelembungkan). Tidak ada bug smart contract, tidak ada kunci dicuri. Akar masalah: izin tanpa kedaluwarsa + threshold rendah + tanpa timelock + blind signing. Ekornya minggu ini: recovery berbasis revenue kolaps, korban menerima 1,04% (riset-2026-12-15.md).

### 3.2 Ledger — diumumkan 11–13 Des 2026 (nonce bias di SDK bersama)

Nonce bias kecil di SDK Ledger (bukan chip/Secure Element, seed tidak bocor) membuat kunci privat bisa direkonstruksi dari cukup banyak signature. Terdampak 8 app sekaligus: Bitcoin <2.6.0 (alamat Taproot bc1p yang pernah mengirim), Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi, Solar. Galaxy Research mencocokkan 25 sweep ~5,67 BTC dengan polanya; estimasi sampai ~1.200 BTC berisiko. Akar masalah: derivasi nonce yang menyimpang di shared library — blast radius-nya semua konsumen SDK. Mitigasi resmi: update + pindahkan dana Taproot lama ke alamat/seed baru. Ini contoh buku teks serangan 1.2 yang diproduksi massal oleh satu cacat implementasi.

### 3.3 Studi Liège + Lighter — 2025–2026 (reuse masih hidup)

Jacquot & Donnet (Univ. Liège, Financial Cryptography 2026) memindai signature enam chain s.d. 30 Jun 2024 dan memulihkan **3.620 kunci privat** murni dari nonce reuse (3.278 di Bitcoin, 119 di Ethereum); nilai puncak alamat terdampak €101 jt (~$106 jt) — itu plafon eksposur, bukan jumlah terbukti dicuri. Honeypot mereka (28 Apr 2025): alamat umpan yang kuncinya sengaja diekspos via reuse disapu bot dalam hitungan detik di Bitcoin, ~3 jam di Ethereum. Penyebab terbesar justru disengaja: satu nonce pendek yang sama dipakai 2,48 jt transaksi Bitcoin demi signature kecil/fee murah. Dan ini bukan relik: Lighter (perps terdesentralisasi) mengungkap insiden 16 Nov di mana akun yang memakai kode signing di luar SDK resmi memakai nonce berulang, kunci direkonstruksi dari signature publik, dana ditarik. Fix-nya sudah ada sejak 2013 (RFC 6979) — yang gagal adalah adopsi di jalur signing non-standar.

## 4. Checklist audit nonce

**Signing (wallet, relayer, keeper, oracle, session key):**
- [ ] Derivasi nonce deterministik standar (RFC 6979 / BIP-340 / Ed25519 spec), dari library teruji — bukan RNG mentah, bukan racikan sendiri?
- [ ] Hedged: entropi tambahan dicampur supaya fault/glitch tidak memaksa nonce yang sama untuk pesan yang sama?
- [ ] Tidak ada pemotongan nonce/`r` demi ukuran signature atau fee?
- [ ] Reduksi modular benar (rejection sampling / wide reduction), bukan `random_256bit % n`?
- [ ] Jalur signing alternatif (SDK pihak ketiga, script ops, HSM, MPC share) memakai derivasi yang sama — atau diam-diam beda?
- [ ] Scan berkala atas signature publik sendiri: `r` berulang per kunci? `r` mencurigakan pendek?
- [ ] Shared SDK/library signing diaudit sebagai blast radius semua konsumennya?

**Izin tanpa kedaluwarsa (multisig, governance, permit):**
- [ ] Ada transaksi durable-nonce yang pernah ditandatangani signer? Siapa memegang byte-nya? Nonce account-nya dipantau?
- [ ] Kebijakan signer menolak `AdvanceNonceAccount` sebagai instruksi pertama di luar flow tercatat?
- [ ] Threshold multisig masuk akal DAN timelock nonzero untuk aksi admin/upgrade/treasury?
- [ ] Alert untuk nonce account baru, perubahan admin, eksekusi proposal di luar jadwal?
- [ ] Permit/approval punya deadline dan jumlah terbatas; tidak ada `max` tanpa alasan tercatat?
- [ ] Rotasi signer/operator disertai advance nonce lama + revoke approval lama?
- [ ] Decode + simulasi penuh sebelum sign, terutama transaksi yang tidak langsung dieksekusi?

**Respons insiden:**
- [ ] `r` berulang terdeteksi = anggap kunci bocor, rotasi + pindahkan dana, jangan tunggu bukti pencurian (bot menyapu dalam detik).
- [ ] Pre-signed tx bocor = advance nonce sekarang juga; itu satu-satunya pencabutan.
- [ ] Bias terkonfirmasi di signer = semua alamat yang pernah sign dari implementasi itu dianggap berisiko, bukan hanya yang sudah disapu.

## 5. Kaitan ke garapan BOS

- Calyx/NEAR dan target Solana berikutnya: cek apakah program/admin flow memakai durable nonce atau pre-signed approval; itu permukaan audit yang jarang dibaca auditor kontrak.
- Setiap program bug bounty yang scope-nya mencakup SDK/client signing: derivasi nonce adalah temuan Critical yang bisa dibuktikan dari signature publik saja, tanpa akses internal.
- Wallet sendiri: hanya pakai jalur signing resmi; script signing racikan untuk farming adalah persis pola insiden Lighter.

## Sumber

- BlockSec (Apr 2026) — Drift: 2-of-5, timelock nol, durable nonce, ~$285,3 jt: https://blocksec.com/blog/drift-protocol-incident-multisig-governance-compromise-via-durable-nonce-exploitation
- Guardian Security — Drift: pre-sign, eksekusi 1 detik berselang, mitigasi timelock/tolak AdvanceNonceAccount: https://guardian.security/blog/drift-exploit-durable-nonce/
- CoinDesk (2 Apr 2026) — durable nonce dijelaskan, blockhash mati 60–90 detik: https://Www.coindesk.com/tech/2026/04/02/how-a-solana-feature-designed-for-convenience-let-an-attacker-drain-usd270-million-from-drift
- xroot.dev — mekanik durable nonce: 150 slot, nonce account 80 byte, fee terkunci, standing capability: https://xroot.dev/blog/solana-durable-nonce-pre-signed-transactions
- Coindaro — studi Liège: 3.620 kunci, €101 jt plafon, honeypot disapu detik: https://www.coindaro.com/ecdsa-nonce-reuse-private-keys-liege-study/
- AInvest (Nov 2026) — honeypot 28 Apr 2025, nonce pendek 2,48 jt tx, insiden Lighter 16 Nov: https://www.ainvest.com/news/bitcoin-bots-real-106-million-ceiling-2611/
- lattices.io (23 Okt 2026) — HNP, lattice LLL, `d = r⁻¹(s·k − h)`: https://www.lattices.io/guides/hidden-number-problem
- laoutaris.cc — konstruksi lattice, kebutuhan sampel `m > 256/(256−L)`: https://laoutaris.cc/blog/ecdsa_hnp_breaker_guide/
- Ledger nonce bias 8 app, Galaxy 25 sweep ~5,67 BTC: riset-2026-12-14.md (sumber TradingView/CryptoBriefing 13 Des)
- Drift/Velocity recovery 1,04%: riset-2026-12-15.md (sumber CoinMarketCap/ETH Navigator 14 Des)
