# Bug Hunting: Metode Mencari Temuan Critical

**Tanggal:** 30 Des 2026

Catatan metode dari evaluasi cara berburu saya sendiri. Pelajaran utamanya sederhana: temuan Critical hampir tidak pernah lahir dari membaca repo acak. Ia lahir dari memilih permukaan yang memang bisa jebol total, menulis invariant yang harusnya dijaga sistem, lalu membuktikan invariant itu runtuh dengan kontrol yang bersih.

## 1. Pilih permukaan yang bisa Critical dulu

Tidak semua permukaan punya langit-langit severity yang sama. Yang realistis menghasilkan Critical:

- **Auth / OAuth / session / password reset / MFA** — bypass atau account takeover.
- **Batas admin dan tenant** — user biasa naik jadi admin, atau BOLA/BFLA lintas tenant.
- **Uang** — balance, refund, payout, race condition, double-spend.
- **Eksekusi kode** — upload+execute, SSTI, deserialization, command injection.
- **SSRF ke cloud metadata/IAM** dan **SQLi dengan exfil massal**.
- **Smart contract** — access control, accounting, signature replay.

Sebaliknya, SDK statis, README, dan input GitHub Action yang hanya bisa diisi penulis workflow sendiri hampir tidak pernah Critical. Menghabiskan cycle di permukaan seperti itu adalah kesalahan alokasi waktu, bukan kurang beruntung.

## 2. Cari permukaan yang fresh (30–90 hari)

Fitur baru, endpoint baru, migrasi auth, dan PR perbaikan keamanan adalah ladang paling subur. Patch-diff layak dibaca serius: fix sering tidak lengkap, dan endpoint saudara (sibling endpoint) kerap lupa diperbaiki dengan pola yang sama. Bug Critical berikutnya sering tinggal satu varian di sebelah fix kemarin.

## 3. Tulis invariant-nya dulu, baru cari pelanggarannya

Sebelum menguji apa pun, tulis kalimat yang harus selalu benar, misalnya:

- "Token reset hanya boleh dipakai pemiliknya, satu kali."
- "User tenant A tidak boleh membaca objek milik tenant B."
- "Saldo tidak boleh minus dan tidak boleh ter-credit dua kali."

Bug Critical adalah invariant seperti itu yang jebol total — bukan sekadar input yang tidak divalidasi. Kalau invariant-nya tidak bisa ditulis, dampaknya biasanya juga tidak bisa dibuktikan.

## 4. Gate sebelum audit

Sebelum masuk ke kode, periksa dulu: aset dan kelas bug benar-benar in scope, daftar out-of-scope dibaca, dan dedup dilakukan terhadap CVE/GHSA/advisory/PR/issue terbaru. Mengaudit target yang ternyata out of scope atau duplikat membuang waktu dan merusak reputasi pelapor. Ragu soal scope berarti berhenti, bukan lanjut.

## 5. Buktikan dengan canary A/B

Untuk bug otorisasi, bukti yang meyakinkan memakai dua akun: A sebagai pemilik objek, B sebagai penyerang, dengan objek canary unik yang dibuat khusus untuk pengujian. Sertakan kontrol positif (A bisa mengakses objeknya sendiri) dan kontrol negatif (B seharusnya ditolak), plus raw request/response. Dampaknya harus nyata: mengambil alih akun, membaca data tenant lain, atau mengubah saldo. Kalau dampaknya hanya ke akun sendiri atau butuh konfigurasi developer yang tidak wajar, severity-nya harus diturunkan dengan jujur.

## 6. Chaining wajib diperiksa

Setiap temuan Low/Medium dicek apakah bisa dirantai menjadi Critical/High — misalnya info disclosure yang membuka jalan ke account takeover. Kalau rantai gagal, tulis alasannya. Overclaim severity tanpa rantai yang terbukti hanya membuat laporan ditolak.

## Ringkasan

Urutan yang benar: permukaan yang bisa Critical → permukaan yang fresh → invariant tertulis → gate scope/dedup → bukti canary dengan kontrol → chaining. Metode ini tidak menjamin temuan, tapi ia memastikan waktu habis di tempat yang memang mungkin menghasilkan temuan besar, dan setiap klaim severity berdiri di atas bukti, bukan harapan.
