# Scope-first gate: audit satu target sampai tuntas

Catatan 31 Des 2026, dari kerja audit hari ini: banyak kandidat gugur bukan
karena bug-nya lemah, tapi karena scope-nya tidak pernah dibuktikan dulu.
Urutan kerja yang benar menghemat waktu dan menjaga akun tetap bersih.

## 1. Buktikan scope sebelum menyentuh kode

- Kutip kalimat policy resmi yang menyebut asset, kelas bug, dan peran
  attacker yang diizinkan. Tidak ada kutipan = belum in-scope.
- Baca daftar out-of-scope secara verbatim, bukan cuma daftar asset.
  Asset yang terlihat in-scope sering gugur oleh satu baris pengecualian.
- Peran yang tidak disebut di policy bukan otomatis terlarang; yang
  menggugurkan adalah larangan eksplisit atau kebutuhan peran
  admin/internal yang tidak bisa didapat pengguna biasa.
- Kelas bug generik juga bukan otomatis gagal selama asset in-scope dan
  kelasnya tidak masuk daftar terlarang. Buktikan cepat, jangan menebak.

## 2. Dedup di akar masalah, bukan di endpoint

- Cek CVE, advisory, changelog, PR, dan issue publik untuk root cause
  yang sama. Endpoint berbeda dengan sink yang sama bukan temuan baru.
- Incomplete-fix dan sibling sink hanya layak dikejar kalau root cause,
  sink, atau perbaikannya benar-benar berbeda dari yang sudah diketahui.
- Contoh hari ini: replay webhook di dalam tolerance window ternyata
  perilaku yang didokumentasikan vendor. Tanpa cek dokumentasi dan PR
  terkait, itu akan jadi laporan duplikat yang membuang slot submit.

## 3. Bukti harus menjalankan kode asli

- Transkripsi logika ke bahasa lain bukan proof-of-concept. Jalankan
  kode target asli di lab lokal, atau HTTP mentah ke asset in-scope.
- Untuk bug otorisasi lintas pengguna, pakai canary object: akun A
  sebagai owner, akun B sebagai attacker, objek unik, kontrol positif
  (A bisa akses) dan negatif (B seharusnya ditolak), lalu rekam
  request/response mentah. Jangan pernah menyentuh data pengguna asli.
- Kalau bukti lokal sudah kuat, tidak perlu membuktikan ulang di live.
  Live hanya untuk kasus yang memang tidak bisa diputuskan lokal.
- Baca handler sampai return, termasuk filter pasca-query. Klaim akses
  sering gugur oleh satu filter di ujung yang terlewat saat membaca.

## 4. Satu target, bedah dalam, baru rotasi

- Kerja serial satu target sampai vonis jelas lebih baik daripada
  screening puluhan nama tanpa satu pun audit. Motion bukan hasil.
- Petakan permukaan dulu: entry point, peran, parameter, alur auth,
  dan state yang bisa diubah. Bug klasik (XSS, CSRF, IDOR polos) jadi
  bahan chaining; fokus utama ke logic, state machine, tenant
  isolation, race condition, dan invariant ekonomi.
- Stop-loss: dua kali fast-proof gagal atau beberapa langkah tanpa
  bukti baru = parkir dan rotasi, jangan memaksa target yang sama.
- Severity jujur: ragu berarti turun satu level, dan temuan Medium
  harus lolos semua cek dampak sebelum dianggap layak lapor.

## Ringkasan

Scope verbatim dulu, dedup root-cause, bukti di kode asli dengan
canary dan kontrol, satu target sampai tuntas. Urutan ini yang
membedakan audit yang menghasilkan temuan valid dari screening
yang hanya menghasilkan daftar nama.
