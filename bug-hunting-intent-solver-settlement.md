# Deep-Dive Bug Hunting — Intent, Solver & Settlement (ERC-7683 / CoW / Across / UniswapX)

**Tanggal:** 23 Des 2026 · **Konteks:** topik berikutnya yang belum ada deep-dive-nya di `~/workspace/crypto/bug-hunting-*.md` (bridge, signature/permit, MEV, dan Solana/Anchor sudah ada; lapisan intent/solver belum). Bahasa Indonesia, padat, praktis.

## 0. Kenapa kelas ini penting sekarang

Intent membalik model transaksi: user menandatangani **hasil yang diinginkan** (jual X, terima minimal Y di chain Z sebelum deadline), bukan rute eksekusi. Solver/relayer/filler mengeksekusi dari inventarisnya sendiri dan menagih settlement belakangan. ERC-7683 (Across + Uniswap Labs) menstandarkan permukaan solver: `IOriginSettler.open()/resolve()` di chain asal, `IDestinationSettler.fill(orderId, originData, fillerData)` di chain tujuan.

Konsekuensi keamanan yang sering luput: **permukaan serang pindah dari kontrak escrow ke tiga tempat lain** — (1) validasi tanda tangan/order di kontrak user (ERC-1271), (2) indexer/event yang dipercaya solver untuk memutuskan fill, (3) bukti settlement yang melepaskan dana escrow. Kontrak settlement bisa sempurna dan tetap ada yang kehilangan uang, seperti dua dari tiga kasus nyata di bawah.

## 1. Peta aktor & trust boundary

| Aktor | Pegang apa | Kalau jahat/keliru |
|---|---|---|
| User / kontrak user (vault, burner, smart account) | Approval token + otoritas tanda tangan (EOA atau ERC-1271) | Order palsu terotorisasi = asetnya dijual ke penerima penyerang |
| Solver / relayer / filler | Inventaris di chain tujuan, gas, kadang bond | Fill order fiktif = bayar dari kantong sendiri tanpa escrow di belakangnya; atau ekstrak surplus/MEV |
| Indexer / SDK event client | Keputusan "deposit ini nyata, layak di-fill" | Event palsu diterima = solver ditipu; event asli terlewat = order macet |
| Settlement / verifikasi (optimistic oracle, messaging bridge, attestation) | Pelepasan escrow di chain asal | Bukti fill palsu = escrow cair tanpa delivery; dispute window = risiko finality |
| Frontend / orderbook off-chain | Order yang ditandatangani user | Domain/registrar hijack = user tanda tangan order penyerang (kontrak bersih, user tetap rugi) |

Aturan audit pertama: **tulis siapa yang rugi di tiap kegagalan**. Di intent, yang rugi sering bukan protokolnya — solver atau kontrak user. Severity laporan harus menyebut korban persisnya.

## 2. Pola kerentanan konkret

### 2.1 ERC-1271: memvalidasi deskripsi, bukan hash yang dieksekusi

Kontrak tanpa private key (fee burner, vault, DAO) mengotorisasi order lewat `isValidSignature(hash, signature)`. Settlement mengirim **hash order yang akan dieksekusi** + data signature. Bug klasik: kontrak men-decode order dari dalam `signature`, memeriksa order *itu* memenuhi syaratnya (penerima benar, minimum benar), lalu mengembalikan magic value — **tanpa pernah membandingkan hash-nya dengan `_hash` yang diberikan**. Penyerang menempelkan salinan order sah sebagai signature pada order palsu apa pun.

```solidity
// RENTAN: _hash diabaikan, yang dicek hanya salinan di signature
function isValidSignature(bytes32 _hash, bytes calldata sig)
    external view returns (bytes4)
{
    Order memory o = abi.decode(sig, (Order));
    require(o.receiver == feeCollector, "receiver");
    require(o.buyAmount >= MIN_OUT, "min");
    return 0x1626ba7e; // ERC-1271 magic — order APA PUN lolos
}

// AMAN: ikat deskripsi yang dicek ke hash yang dieksekusi
function isValidSignature(bytes32 hash, bytes calldata sig)
    external view returns (bytes4)
{
    Order memory o = abi.decode(sig, (Order));
    require(hashOrder(o) == hash, "hash mismatch"); // <-- baris yang hilang
    require(o.receiver == feeCollector, "receiver");
    require(o.buyAmount >= MIN_OUT, "min");
    require(o.validTo >= block.timestamp, "expired");
    return 0x1626ba7e;
}
```

Varian sekeluarga: memeriksa sebagian field saja (receiver dicek, `sellToken`/`sellAmount` tidak), domain separator salah chain, tidak ada deadline, order yang sama bisa di-replay karena tidak ada nonce/filled-amount tracking di sisi kontrak user.

### 2.2 Event forgery: indexer percaya bentuk, bukan asal

Solver memutuskan fill dari event (`FundsDeposited`, `FilledRelay`, `Open`). Di EVM, log terikat alamat kontrak penerbit. Di Solana/Anchor, event CPI adalah inner instruction ke program itu sendiri dengan prefix discriminator 8-byte `e445a52e51cb9a1d` — client yang hanya mengecek "inner instruction ke program X dengan akun event_authority" tanpa mengecek discriminator bisa ditipu wrapper program yang CPI ke instruksi read-only sambil menempelkan payload event karangan.

```ts
// RENTAN (pola CVE-2026-84996): bentuk cocok = dianggap event asli
if (ix.programId.equals(spokePool) && ix.accounts[0].equals(eventAuthority)) {
  const event = decodeEvent(ix.data.subarray(8)); // 8 byte pertama dibuang tanpa dicek
  handleDeposit(event); // deposit fiktif masuk antrean fill
}

// AMAN: discriminator wajib, lalu verifikasi state escrow sebelum fill
const ANCHOR_EVENT_DISC = Buffer.from("e445a52e51cb9a1d", "hex");
if (!ix.data.subarray(0, 8).equals(ANCHOR_EVENT_DISC)) return; // bukan emit_cpi!
const event = decodeEvent(ix.data.subarray(8));
// Pertahanan kedua: jangan fill hanya dari event — cek escrow on-chain
const escrow = await fetchDepositState(event.depositId);
if (!escrow || escrow.amount < event.amount) return;
```

Prinsip umum, berlaku semua chain: **event adalah klaim, state adalah bukti.** Solver yang fill murni dari event tanpa membaca escrow/deposit state adalah target phantom deposit.

### 2.3 Replay & double-fill settlement

- `orderId` tidak unik global: tanpa binding chain asal + settler + nonce user, fill yang sama bisa diklaim di dua settler/chain.
- Partial fill: `filledAmount` tidak diakumulasi, atau rounding membuat total fill > input escrow.
- Cancel vs fill race: user cancel di chain asal sementara solver sudah fill di tujuan; siapa menanggung, dan apakah cancel bisa dipakai untuk mencuri fill yang sudah terjadi.
- Deadline asimetri: `fillDeadline` di tujuan lebih panjang dari `open` expiry di asal → solver fill order kedaluwarsa dan settlement menolak membayarnya (solver rugi) atau sebaliknya escrow cair untuk fill terlambat.

```solidity
// RENTAN: fill dicatat per orderId saja, tanpa akumulasi & tanpa binding asal
function fill(bytes32 orderId, bytes calldata originData, bytes calldata fillerData) external {
    Order memory o = decode(originData);
    token.transfer(o.recipient, o.outputAmount); // bisa dipanggil ulang
    emit Filled(orderId, msg.sender);
}

// AMAN: sekali jalan, terikat konteks, deadline ditegakkan
function fill(bytes32 orderId, bytes calldata originData, bytes calldata fillerData) external {
    Order memory o = decode(originData);
    require(o.originChainId == EXPECTED_ORIGIN && o.originSettler == EXPECTED_SETTLER);
    require(block.timestamp <= o.fillDeadline, "expired");
    require(!filled[orderId], "already filled");       // atau akumulasi partial
    filled[orderId] = true;                              // efek sebelum interaksi
    token.transfer(o.recipient, o.outputAmount);
    emit Filled(orderId, msg.sender);
}
```

### 2.4 originData / fillerData tidak divalidasi terhadap order

ERC-7683 sengaja membuat `originData` opak per protokol. Bug muncul saat destination settler percaya field di `fillerData` (penerima, jumlah, token) yang seharusnya berasal dari order yang ditandatangani user. Setiap field yang menentukan **siapa menerima berapa apa** wajib berasal dari data terotorisasi, bukan data solver. Uji: ubah satu field fillerData, apakah fill tetap lolos dengan penerima berbeda?

### 2.5 Eksklusivitas & surplus solver

Exclusive filler window yang tidak ditegakkan on-chain (hanya konvensi off-chain) = solver lain bisa menyalip; sebaliknya eksklusivitas tanpa deadline = satu solver macet mengunci order. Surplus (selisih harga eksekusi vs limit user) yang seluruhnya ke solver tanpa batas = insentif fill di harga limit persis; cek apakah protokol menjanjikan surplus sharing dan apakah ditegakkan kontrak atau cuma janji UI.

### 2.6 Settlement proof = keamanan bridge yang diwarisi

ERC-7683 agnostik soal verifikasi. Across memakai optimistic oracle (dispute window), yang lain messaging bridge/attestation. Audit intent tanpa audit lapisan verifikasinya = audit setengah: tanya berapa lama dispute window, siapa bisa dispute, bond berapa, dan apa yang terjadi kalau oracle/messaging-nya yang jebol. Standar tidak menyelesaikan verifikasi; ia mewarisinya.

## 3. Checklist audit intent/solver

- [ ] ERC-1271: `hashOrder(decoded) == hash` ditegakkan? Semua field ekonomi dicek (sell/buy token, amount, receiver, validTo, fee)? Domain separator chain + settler benar?
- [ ] Replay: nonce/filledAmount per order; order yang sama di chain/settler lain ditolak; signature malleability ditangani.
- [ ] Event client/indexer: discriminator + program + event authority dicek semua; solver verifikasi escrow state on-chain sebelum fill, bukan event saja.
- [ ] Fill: orderId unik global (origin chain + settler + nonce), double-fill/partial-fill akumulasi benar, CEI sebelum transfer.
- [ ] Deadline: fillDeadline vs expiry asal konsisten; cancel race punya pemilik risiko yang jelas dan ditegakkan kontrak.
- [ ] originData/fillerData: penerima/jumlah/token hanya dari data terotorisasi user; fuzz satu field fillerData.
- [ ] Eksklusivitas solver ditegakkan on-chain dengan batas waktu; surplus sharing sesuai janji protokol.
- [ ] Settlement: mekanisme verifikasi, dispute window, bond, dan kegagalan oracle/messaging dianalisis; finality chain asal vs tujuan.
- [ ] Approval: user approve ke siapa (settler/VaultRelayer), bisa dicabut, tidak ada approval tak terbatas ke solver individu.
- [ ] Frontend/orderbook: domain, signing UI menampilkan field yang benar-benar ditandatangani (blind signing = risiko user).
- [ ] Korban tiap kegagalan dinamai: user, solver, protokol, atau LP — severity mengikuti korban dan jumlahnya.

PoC wajib per pola: (1) order palsu + signature salinan order sah harus revert di ERC-1271; (2) event karangan tanpa escrow tidak boleh memicu fill; (3) fill kedua orderId sama harus revert; (4) fillerData penerima diganti harus revert.

## 4. Contoh nyata 2024–2026

1. **Across SDK CVE-2026-84996 — phantom deposit Solana (diumumkan 16 Des 2026, CVSS 8.7).** `@across-protocol/sdk` 4.2.0–<4.4.13: `SvmCpiEventsClient.processEventFromTx` men-decode inner instruction apa pun ke SVM SpokePool yang akun tunggalnya `__event_authority` PDA sebagai event Anchor, membuang 8 byte pertama **tanpa mengecek discriminator** `e445a52e51cb9a1d`. Wrapper program yang CPI ke instruksi read-only `GetUnsafeDepositId` sambil menempel payload karangan menghasilkan `FundsDeposited`/`FilledRelay` palsu tanpa escrow. Indexer/relayer yang memakai SDK rentan bisa ditipu fill deposit fiktif. Fix 4.4.13 (sudah rilis 17 Jul 2026, ~5 bulan sebelum CVE terbit) mewajibkan prefix discriminator. **Eksploitasi nyata: tidak ada bukti di sumber yang dicek** — ini kerentanan terungkap, bukan hack terkonfirmasi; risiko tersisa = operator yang masih di versi lama. Akar: validasi bentuk event tanpa validasi asal (§2.2 persis).
2. **Curve CowSwapBurner — ERC-1271 hash diabaikan (10 Nov 2026, $38.205,76).** Burner fee DAO (live sejak Jun 2024) menjual token fee lewat CoW; `isValidSignature`-nya memeriksa order di dalam signature (crvUSD keluar, penerima FeeCollector, minimum 500 crvUSD) tapi **mengabaikan parameter `_hash`**. Penyerang menempel salinan satu order sah ke 138 order palsu (135 token) yang membayar USDC ke alamatnya; 133 settle dalam 17 menit. Emergency DAO menonaktifkan burner 13:59 UTC hari yang sama; Curve mengungkap 17 Nov, pool/lending/crvUSD tidak tersentuh, dana tidak kembali. Akar: §2.1 persis — deskripsi dicek, eksekusi tidak diikat.
3. **Balancer fee burner — pola sama, 17 hari lebih dulu (24 Okt 2026, ~$1.512).** Investigasi Bitquery: 26 order palsu dalam 17 menit mengambil 0,64 ETH dari burner Balancer di Ethereum dengan trik signature salinan yang sama; dari 11.021 penjualan burner di 4 chain, 164 membayar penyerang, semuanya di dua drain ini. **Tidak ditemukan pernyataan publik Balancer** di sumber yang dicek — statusnya temuan investigasi pihak ketiga, bukan pengakuan protokol. Pelajaran tambahan: kode burner yang di-fork menyebarkan bug yang sama ke banyak DAO; audit satu deployment = petakan semua fork-nya.

Benang merah ketiganya: **kontrak settlement/intent-nya sendiri tidak jebol.** Yang jebol adalah pengikat antara klaim dan bukti — hash vs deskripsi, event vs escrow, salinan vs eksekusi. Di situlah audit intent harus mulai.

## Sumber

- CVE-2026-84996 Across SDK (16 Des 2026, CVSS 8.7, fix 4.4.13, tanpa bukti eksploitasi): https://cve.vigilbase.com/cve/CVE-2026-84996 · https://feedly.com/cve/CVE-2026-84996
- Curve CowSwapBurner 10 Nov 2026, 138 order, $38.205,76, `_hash` diabaikan: https://davefinances.com/curve-finance-loses-38206-in-fee-contract-exploit/ · https://www.altcoinbuzz.io/38-206-drained-from-curve-fee-contract-in-signature-flaw
- Balancer burner 24 Okt 2026, 26 order, ~$1.512, investigasi Bitquery tanpa pernyataan Balancer: https://www.bitquery.io/investigations/balancer-hack-cowswap-fee-burner
- Arsitektur ERC-7683 & lapisan verifikasi settlement: https://www.fieldelevate.com/blog/intent-based-architectures-death-of-order-book · https://blocking.net/reports/intent-solvers-and-mev-for-autonomous-agents/
