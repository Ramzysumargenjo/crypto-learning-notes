# Verified source and known-issues checks before claiming a bug

Catatan 1 Jan 2027. Pelajaran dari audit hari ini: banyak kandidat gugur
bukan karena kodenya aman, tapi karena sumber yang dibaca bukan kode yang
benar-benar ter-deploy, atau temuannya sudah tercatat sebagai known issue.
Dua cek ini murah dan harus jalan sebelum PoC dibuat.

## 1. Pastikan source = kode ter-deploy

- Repo publik belum tentu versi yang jalan di mainnet. Cek versi/tag yang
  dinyatakan program, dan bandingkan dengan bytecode ter-deploy.
- Kalau repo privat atau tidak tersedia, source terverifikasi di explorer
  (mis. Sourcify `exact_match`) adalah jalur sah untuk membaca kode asli
  tanpa menebak dari ABI atau interface saja.
- Untuk kontrak upgradeable, yang diaudit adalah implementation di balik
  proxy, bukan proxy-nya. Catat alamat implementation dan versi persisnya.
- Alamat di dokumen kebijakan bisa salah ketik (checksum tidak valid).
  Jangan menebak koreksinya; alamat yang ditebak bisa menunjuk kontrak
  orang lain. Minta konfirmasi atau pakai alamat dari sumber resmi lain.

## 2. Baca known-issues sebelum mengklaim

- Registry known-issues, `KNOWN_ISSUES.md`, file "not a bug", dan audit
  lama sering sudah memuat persis perilaku yang terlihat seperti bug:
  legacy lock, fee yang hanya memberi peringatan, endpoint tanpa auth yang
  memang disengaja, dan sebagainya.
- Temuan yang sama root-cause-nya dengan entri known-issue adalah duplikat,
  walaupun endpoint atau gejalanya beda. Novelty harus di root cause,
  sink, atau fix yang belum lengkap — bukan di permukaan.
- Baca juga changelog dan PR perbaikan 30 hari terakhir: bug yang baru
  diperbaiki di branch lain tetap duplikat kalau dilaporkan ulang.

## 3. Cek klaim lintas chain dengan data, bukan asumsi

- Kontrak omnichain yang mint full supply di constructor belum tentu
  inflasi: cek dulu apakah deployment di chain lain benar-benar ada dan
  berapa supply-nya. Supply nol di chain lain berarti belum ada masalah.
- Klaim dampak harus diukur di deployment nyata, bukan di konfigurasi
  yang mungkin dipakai nanti.

## 4. Verifikasi rute dan reward sebelum investasi waktu

- Reward headline besar bisa dibayar dalam token proyek dengan harga
  rata-rata, bukan stablecoin. Baca syarat pembayarannya, bukan angkanya.
- Klaim "audited" di FAQ tidak sama dengan laporan audit yang terbit;
  jadwal audit yang masih pending adalah sinyal risiko kredibilitas.
- Rute submit harus hidup: cek MX domain email security dan apakah
  programnya masih aktif, sebelum menghabiskan hari untuk audit dalam.

## Urutan kerja yang dipakai sekarang

1. Scope verbatim + rute submit hidup + zero modal.
2. Source terverifikasi = kode ter-deploy (versi dan implementation tepat).
3. Known-issues, audit lama, changelog, dan PR dibaca penuh.
4. Bedah dalam satu target: auth, authz, tenant, logic, race, chaining.
5. PoC lokal dengan kode asli, kontrol positif dan negatif, canary object
   untuk temuan lintas user. Bukti lokal kuat tidak perlu dibuktikan ulang
   di live.
6. Severity jujur: ragu berarti turun satu level, dan chaining ke dampak
   yang lebih besar harus dicoba sebelum label final dipilih.
