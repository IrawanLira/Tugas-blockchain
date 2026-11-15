# Jawaban Refleksi — Latihan Blockchain

**Nama:** IRAWAN LIRA
**NIM:** 202355202022
**Kelas:** 7A

> Salin output `python cek_nilai.py` Anda di bawah ini:

```
Memeriksa kode di folder: latihan/


==============================================================
Level Materi                           Lulus      Status
--------------------------------------------------------------
1     Fungsi hash SHA-256                7/7     SELESAI
2     Blockchain dasar (GfG)             8/8     SELESAI
3     Eksperimen tampering               9/9     SELESAI
4     Transaksi dalam blok             13/13     SELESAI
5     PoW dengan nonce                 10/10     SELESAI
6     Eksperimen difficulty            13/13     SELESAI
7     Tanda tangan digital             10/10     SELESAI
8     Jaringan & konsensus               7/7     SELESAI
9     Reward & saldo                   13/13     SELESAI
--------------------------------------------------------------
TOTAL                                  90/90        100%
==============================================================
```

---

## Level 1 — Fungsi Hash
1. Disebut **"sidik jari digital"** karena fungsi hash mengubah data berukuran apa pun menjadi kode heksadesimal berukuran tetap (256 bit / 64 karakter pada SHA-256) yang unik merepresentasikan isi data tersebut.
   Tiga sifat fungsi hash kriptografis:
   - **Deterministik:** input yang sama selalu menghasilkan hash yang sama persis.
   - **Satu arah (*pre-image resistance*):** tidak dapat dibalik untuk mengetahui input asli dari nilai hash-nya.
   - **Tahan tumbukan & *Avalanche Effect*:** sangat sulit mencari dua input berbeda yang menghasilkan hash sama, dan perubahan sekecil apa pun pada input akan mengubah ~50% bit output.

2. Hasil percobaan `persen_bit_berbeda()` pada 3 pasangan teks yang hanya berbeda 1 huruf:
   - `'Teknologi Blockchain'` vs `'teknologi Blockchain'`: **48.83%** bit berbeda
   - `'Irawan Lira'` vs `'Irawan lira'`: **50.00%** bit berbeda
   - `'hello world'` vs `'hello World'`: **51.56%** bit berbeda
   Rata-rata perubahan mendekati 50% (efek avalanche).

3. Jika `hash_dict` **tidak** memakai `sort_keys=True`, dua dictionary dengan isi yang sama tetapi urutan key berbeda (`{"x": 1, "y": 2}` vs `{"y": 2, "x": 1}`) bisa menghasilkan string JSON yang berbeda sehingga hash-nya pun ikut berbeda. Di blockchain, hal ini berbahaya karena node yang menyusun ulang urutan field dalam memori atau saat transfer JSON akan menghitung hash blok yang tidak cocok dan menolak blok yang sebenarnya sah (menyebabkan kegagalan konsensus).

## Level 2 — Blockchain Dasar
1. `previous_hash` berfungsi menyimpan hash dari blok sebelumnya untuk merangkai blok-blok menjadi satu rantai yang saling mengunci (*chain*). Nilai pada blok genesis diisi `"0"` sebagai penanda konvensi karena blok genesis adalah blok pertama dan belum memiliki blok pendahulu.

2. Hasil menjalankan demo (`Blockchain(difficulty=d)`, menambang 4 blok) untuk difficulty 3, 4, dan 5:

| Difficulty | Proof blok #2 | Perkiraan waktu (4 blok) |
|---|---|---|
| 3 | 533 | ~0.0185 detik |
| 4 | 533 | ~0.1079 detik |
| 5 | 632238 | ~3.1436 detik |

*(Catatan: untuk blok #2 kebetulan `proof=533` sudah menghasilkan hash dengan ≥4 angka nol sehingga memenuhi difficulty 3 dan 4, namun untuk blok berikutnya difficulty 4 jauh lebih lama dan difficulty 5 melonjak hingga ~3.14 detik.)*

## Level 3 — Tampering
1. Ketika data pada blok posisi *k* diubah, nilai `hash_blok(chain[k])` langsung berubah. Blok di posisi *k+1* masih menyimpan `previous_hash` yang mengacu pada hash lama blok *k*, sehingga pemeriksaan `chain[k+1]['previous_hash'] != hash_blok(chain[k])` gagal tepat di indeks **k+1**.

2. Perubahan pada **blok terakhir** tidak terdeteksi oleh `cari_tautan_putus` karena tidak ada blok sesudahnya (*k+1*) yang memegang `previous_hash` blok terakhir tersebut, sementara di Level 3 blok juga tidak menyimpan dan mengecek hash dirinya sendiri.

3. Kelemahan desain PoW di artikel GeeksforGeeks adalah perhitungan validasi proof (`SHA-256(str(proof**2 - previous_proof**2))`) **hanya bergantung pada angka proof** tanpa mengikutsertakan isi data blok (`data` / `transactions`) ataupun `previous_hash`. Akibatnya, penyerang cukup menjalankan `sambung_ulang` untuk memperbarui `previous_hash` tanpa harus mengulang PoW.

## Level 4 — Transaksi
1. Transaksi menunggu dulu di `pending_transactions` (mempool) karena penambangan blok baru melalui PoW membutuhkan biaya komputasi dan waktu; jauh lebih efisien mengumpulkan banyak transaksi sekaligus ke dalam satu blok sebelum dikonfirmasi oleh miner.

2. `create_block` harus memakai salinan `list(self.pending_transactions)` agar field `transactions` di dalam blok menjadi objek list baru yang terpisah. Jika tidak disalin (atau dikosongkan menggunakan `.clear()` pada referensi yang sama), transaksi pada blok yang sudah ditambang akan ikut terhapus saat mempool dikosongkan, atau ikut bertambah ketika transaksi pending baru masuk.

## Level 5 — PoW dengan Nonce
1. Di Level 5, seluruh isi blok (`index`, `timestamp`, `transactions`, `previous_hash`, dan `nonce`) ikut di-hash oleh `hash_block()`, dan hasilnya disimpan sebagai `block['hash']` yang wajib diawali `difficulty` angka nol. Jika satu blok diubah, hash-nya tidak lagi memenuhi target nol dan tidak cocok dengan `previous_hash` blok berikutnya, sehingga sekadar menyambung ulang tanpa menambang ulang semua `nonce` dari blok yang diubah sampai blok terakhir pasti ditolak oleh `chain_valid()`.

2. Saat demo `python latihan/level05_pow_nonce.py` dijalankan (difficulty 4), penyerang membutuhkan **268.476** percobaan hash untuk menambang ulang blok #1 sampai #3 (3 blok).
   Jika rantai berisi **1.000 blok** dengan **difficulty 6**: rata-rata teoretis percobaan per blok adalah $16^6 = 16.777.216$ percobaan, sehingga total biayanya sekitar $1.000 \times 16^6 \approx 1,68 \times 10^{10}$ (**~16,78 miliar percobaan hash**).

## Level 6 — Difficulty
1. Hasil eksperimen `python latihan/level06_difficulty.py` (`n=5`):

```text
Diff |  Rata percobaan |  Teori 16^d | Rata detik
----------------------------------------------------
   1 |              25 |          16 |     0.0000
   2 |             231 |         256 |     0.0002
   3 |            6983 |        4096 |     0.0064
   4 |           64827 |       65536 |     0.0584
   5 |         1396848 |     1048576 |     1.2905
```

   Hasilnya mendekati orde $16^d$ (dengan variasi acak wajar karena sifat probabilistik dan ukuran sampel kecil `n=5`). Basis **16** muncul karena hash SHA-256 direpresentasikan dalam **heksadesimal** (`0–9`, `a–f`) yang memiliki 16 kemungkinan karakter per digit, sehingga peluang satu digit bernilai `'0'` adalah $1/16$, dan untuk $d$ angka nol di depan peluangnya $(1/16)^d = 1/16^d$.

2. Waktu blok perlu dijaga stabil agar kecepatan konfirmasi transaksi dan laju pencetakan koin baru tetap konsisten walaupun total kekuatan komputasi (*hashrate*) penambang berubah-ubah. Jika blok terlalu cepat terbentuk, jumlah *fork* meningkat dan keamanan turun; jika terlalu lambat, transaksi menumpuk terlalu lama di mempool.

## Level 7 — Tanda Tangan Digital
1. Perbedaan perannya:
   - **Kunci privat:** kode rahasia untuk menandatangani transaksi (membuktikan kepemilikan dana, tidak boleh dibagikan).
   - **Kunci publik:** pasangan terbuka dari kunci privat yang digunakan siapa saja untuk memverifikasi keabsahan tanda tangan.
   - **Alamat (*address*):** hasil hash dari kunci publik (lebih ringkas) yang dipakai sebagai identitas pengirim/penerima (`sender`/`recipient`) seperti nomor rekening.

2. Pada `test_mencuri_atas_nama_orang_lain`, fungsi `verifikasi()` mengembalikan `True` karena penipu memang menandatangani dengan kunci privatnya sendiri dan diperiksa dengan kunci publiknya sendiri. Namun `transaksi_sah()` tetap mengembalikan `False` karena ia juga memastikan `tx['sender']` (yang dicantumkan alamat Ani) harus cocok dengan alamat yang berasal dari kunci publik si penandatangan—dan keduanya tidak cocok.

3. Jika kunci privat **hilang**, dana di alamat tersebut terkunci permanen dan tidak ada siapa pun yang bisa mengakses atau memulihkannya. Jika **dicuri**, pencuri dapat membuat tanda tangan sah atas nama kita dan memindahkan seluruh saldo tanpa bisa dibatalkan.

## Level 8 — Jaringan & Konsensus
1. Kondisi *fork* pada demo `level08_jaringan.py`:

```text
Saat fork:
Genesis -> [tx1] ─┬─> (berhenti)             [Node A, panjang 2]
                  ├─> [tx-B]                 [Node B, panjang 3]
                  └─> [tx-C1] -> [tx-C2]     [Node C, panjang 4]

Setelah resolve_conflicts():
Genesis -> [tx1] -> [tx-C1] -> [tx-C2]       [Node A, B, C sepakat, panjang 4]
(Blok [tx-B] milik Node B gugur / menjadi orphan block)
```

2. Transaksi `fork-B` dikeluarkan dari rantai utama yang menang (menjadi *orphan block*), sehingga bagi jaringan transaksi tersebut dianggap batal/belum terkonfirmasi (harus masuk mempool lagi jika masih valid). Itulah sebabnya di Bitcoin disarankan **menunggu 6 konfirmasi** (ada 6 blok baru di atas blok transaksi) supaya probabilitas cabang kita disalip oleh rantai lain menjadi hampir nol.

3. Output pengujian 3 node HTTP `level08_server.py` (port `5001`, `5002`, `5003`):

```text
1. POST http://127.0.0.1:5001/nodes
{
  "message": "Peer ditambahkan",
  "peers": ["http://127.0.0.1:5002", "http://127.0.0.1:5003"]
}

2. GET http://127.0.0.1:5002/mine_block (2 kali)
Blok 1 -> index: 1, nonce: 19450, hash: "00006effc5d7289af1c555490aa0382be62a74017cef89d341337b30bd010c59"
Blok 2 -> index: 2, nonce: 87497, hash: "0000749710be6e727008120f872e13969439fe9361f8e63e432135d766bf8d3e"

3. GET http://127.0.0.1:5001/get_chain (sebelum resolve)
{"length": 1}

4. GET http://127.0.0.1:5001/resolve
{"length": 3, "message": "Rantai diganti dengan yang terpanjang"}

5. GET http://127.0.0.1:5001/get_chain (setelah resolve)
{"length": 3, "indexes": [0, 1, 2], "miners": ["genesis", "node-5002", "node-5002"]}

6. GET http://127.0.0.1:5001/valid
{"message": "The Blockchain is valid."}
```

## Level 9 — Reward & Saldo
1. Koin pertama berasal dari **transaksi *coinbase*** (`sender = "0"` / `SISTEM`) yang dicetak otomatis saat penambang menambang blok baru lewat fungsi `mine()`.

2. `chain_valid` hanya memeriksa kebenaran teknis blok dan kriptografi (format hash, target difficulty, dan tautan `previous_hash`), bukan aturan ekonomi. Tanpa `validasi_ekonomi`, blok yang hash-nya valid bisa saja diam-diam mencetak hadiah coinbase berlebihan atau membelanjakan koin dari pengirim yang saldonya tidak cukup.

3. Pada **model saldo akun** (Level 9), sistem menghitung/menyimpan saldo bersih tiap alamat dari total masuk dikurangi keluar. Pada **model UTXO** (Bitcoin), sistem tidak menyimpan angka saldo per alamat; setiap transaksi membelanjakan output transaksi sebelumnya (*Unspent Transaction Output*) secara utuh dan mengirimkan selisihnya kembali sebagai uang kembalian (*change*) ke alamat pengirim.
