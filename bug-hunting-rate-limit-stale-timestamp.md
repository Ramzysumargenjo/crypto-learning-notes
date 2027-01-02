# Rate limit: stale timestamp dan burst allowance

Catatan belajar 2 Jan 2027, dari audit kode publik hari ini. Pola generik,
tanpa menyebut target mana pun.

## Pola token bucket yang umum

Banyak kontrak membatasi aksi sensitif (mint, update parameter, withdraw)
dengan token bucket sederhana:

- `maxAllowance`: jatah maksimum per interval.
- `allowance`: jatah tersisa saat ini.
- `lastSet`: timestamp terakhir allowance diisi ulang.
- Fungsi replenish: kalau `block.timestamp - lastSet >= interval`,
  allowance di-reset ke `maxAllowance` dan `lastSet` diperbarui.

Tujuannya jelas: membatasi dampak kalau key yang berwenang bocor atau
berperilaku jahat. Dalam satu interval, kerusakan maksimum seharusnya
`maxAllowance`, bukan tanpa batas.

## Kesalahan halus: early-return tanpa update timestamp

Varian yang perlu dicurigai saat audit:

```solidity
function _replenish() internal {
    if (allowance == maxAllowance) return; // <-- lastSet TIDAK diperbarui
    if (block.timestamp - lastSet >= interval) {
        allowance = maxAllowance;
        lastSet = block.timestamp;
    }
}
```

Skenario burst-nya:

1. Kontrak idle lebih lama dari `interval`, allowance masih penuh
   (`== maxAllowance`), tapi `lastSet` sudah sangat lama.
2. Caller memakai seluruh jatah: allowance turun ke 0.
3. Caller memanggil lagi di timestamp yang sama. Replenish melihat
   `block.timestamp - lastSet >= interval` (elapsed lama yang belum
   pernah "dihabiskan"), jadi allowance diisi penuh lagi seketika.
4. Caller memakai jatah kedua. Total dalam satu momen: `2 x maxAllowance`.

Panggilan ketiga akan revert, jadi dampaknya bounded 2x, bukan unlimited.
Tetap saja, batas yang dijanjikan rate limit dilanggar tepat pada skenario
yang ingin dicegah: key kompromi sesudah masa idle.

## Cara membuktikan secara lokal

Uji dengan kode asli, bukan transkrip logika:

- Deploy kontrak asli di fork/lab lokal, stub hanya dependensi pinggir
  (token mock, ownable) yang tidak menyentuh logika rate limit.
- Kontrol positif: idle >= interval, pakai jatah penuh dua kali di
  timestamp sama, keduanya sukses, total = 2x max.
- Kontrol negatif 1: panggilan ketiga di timestamp sama harus revert.
- Kontrol negatif 2: tanpa idle (baru saja dipakai), pemakaian kedua
  langsung harus revert.
- Kontrol negatif 3: caller tidak berwenang harus revert di semua langkah.

Kalau kontrol negatif ikut lolos, yang terbukti bukan bug-nya, tapi
harness-nya yang salah.

## Perbaikan yang benar

Perbarui `lastSet` setiap kali replenish dievaluasi saat allowance penuh,
atau hitung replenish proporsional terhadap waktu yang berlalu dan selalu
geser `lastSet` ke timestamp saat ini:

```solidity
function _replenish() internal {
    if (block.timestamp - lastSet >= interval) {
        allowance = maxAllowance;
        lastSet = block.timestamp;
    }
}
```

Menghapus early-return saja sudah menutup burst di atas, karena elapsed
lama terbuang pada evaluasi pertama, bukan disimpan untuk pemakaian kedua.

## Checklist audit rate limit

- Apakah `lastSet` diperbarui di semua jalur, termasuk early-return?
- Apakah elapsed waktu bisa "ditabung" lalu dihabiskan dua kali?
- Apakah sibling function (kontrak/parameter lain dengan pola sama)
  punya root cause yang sama?
- Severity jujur: precondition key berwenang + idle membuat ini biasanya
  Medium, bukan High, selama burst-nya bounded. Jangan overclaim.
- Chaining: gabungan dua burst di kontrak berbeda tetap bounded masing-
  masing 2x; tanpa jalur unlimited, jangan dipaksakan naik severity.
