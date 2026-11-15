# Laporan Tugas Personal 2 — Blockchain Level 6–9

- **Nama:** IRAWAN LIRA
- **NIM (4 digit terakhir):** 2022
- **Dibuat:** 2026-11-11 20:11  (waktu proses 0.1 detik)
- **Kode verifikasi:** `A7336669EF5C`

> Bagian hasil dibuat otomatis. Jangan diubah: dosen menghitung ulang semua angka dari data Anda.
> Isi bagian **Analisis** dengan kata-kata Anda sendiri.

## Level 6 — Mining data pribadi dan jejak difficulty

Data yang ditambang: `IRAWAN LIRA|2022|2003-08-03`

| Difficulty | Nonce | Percobaan | Teori 16^d | Hash |
|---|---|---|---|---|
| 1 | 12 | 13 | 16 | `0bd08684b94521fff074…` |
| 2 | 60 | 61 | 256 | `003c8f8e4a3d25ebcb12…` |
| 3 | 14080 | 14.081 | 4.096 | `0004c551a972e49c9fff…` |
| 4 | 25087 | 25.088 | 65.536 | `0000eaa93f22bef3e838…` |

- Difficulty awal (dari NIM): **3**, target waktu blok 10 detik
- Waktu blok simulasi (dari NIM + tanggal + bulan lahir): 8, 0, 8, 8, 0, 12, 0, 32 detik
- Jejak difficulty (Modifikasi 6): **3, 4, 4, 4, 5, 5, 6, 5**

## Level 7 — Kunci dan tanda tangan dari data pribadi

- Kunci publik (32 karakter awal): `e2b86ca44657d8b5bb62616430e3ba55…`
- Alamat Anda: `1f78c68005913bcbab97618d5ad1908b9f7fe032`
- Transaksi: kirim **3** ke TEMAN_A
- Tanda tangan: `edf2755f6d12ab6f4450713920b9e839135932c85db0c451…`
- Tanda tangan selalu sama saat diulang: True
- Transaksi sah: **True**; setelah amount diubah: **False**
- Penipu memakai alamat Anda: tanda tangannya valid dengan kuncinya = True, transaksinya sah = **False**

## Level 8 — Jaringan dan fork pribadi

- Jumlah node: **3**; blok pribadi tiap node: [3, 1, 3]
- Panjang rantai saat fork: [5, 3, 5]
- Setelah resolve_conflicts: [5, 5, 5], sepakat = **False**
- Setelah blok pemecah seri: [6, 6, 6], sepakat = **True**
- Pemenang fork: **IRAWAN-1**; blok terbuang (orphan): **4**
- Hash ujung rantai: `00bcf9a4bd777f77d37eb988…`

## Level 9 — Ekonomi dengan halving

- Hadiah awal: **32**, halving setiap **2** blok
- Hadiah blok 1–6 (Modifikasi 9): **32, 32, 16, 16, 8, 8**

| Alamat | Saldo |
|---|---|
| IRAWAN LIRA | 76 |
| TEMAN_A | 17 |
| TEMAN_B | 19 |

- Total suplai: **112**
- Belanja melebihi saldo ditolak: True
- Validasi ekonomi: **True**; setelah hadiah blok 1 dicurangi: **False**

## Analisis (isi dengan kata-kata Anda sendiri)

1. **Level 6.** Bandingkan kolom Percobaan dengan Teori 16^d pada tabel Anda. Mengapa bisa berbeda jauh? Lalu jelaskan jejak difficulty Anda (3, 4, 4, 4, 5, 5, 6, 5): pada langkah mana difficulty naik, tetap, dan turun, dan mengapa?

   _Jawaban:_
   Pada tabel eksperimen, nilai percobaan aktual (`13`, `61`, `14.081`, `25.088`) berbeda cukup jauh dari nilai teoretis $16^d$ (`16`, `256`, `4.096`, `65.536`) — misalnya pada difficulty 3 butuh `14.081` percobaan (lebih dari 3 kali lipat teori `4.096`), sedangkan pada difficulty 4 hanya butuh `25.088` percobaan (kurang dari setengah teori `65.536`). Hal ini terjadi karena proses mining SHA-256 bersifat acak (*probabilistik* / distribusi geometrik): setiap tebakan *nonce* memiliki peluang sukses $1 / 16^d$, dan $16^d$ hanyalah **rata-rata teoretis** untuk banyak percobaan, bukan batas pasti untuk satu data tertentu. Untuk satu input (`IRAWAN LIRA|2022|2003-08-03`), *nonce* yang cocok bisa kebetulan ketemu sangat cepat atau sangat lambat.

   Untuk jejak difficulty dengan awal `3`, target `10` detik (naik jika `< 5` detik, turun jika `> 20` detik, tetap jika `5–20` detik), urutan waktunya adalah `8, 0, 8, 8, 0, 12, 0, 32` detik:
   - Langkah 1 (`8` dtk): dalam rentang 5–20 → **tetap `3`**
   - Langkah 2 (`0` dtk): `< 5` → **naik menjadi `4`**
   - Langkah 3 (`8` dtk): dalam rentang 5–20 → **tetap `4`**
   - Langkah 4 (`8` dtk): dalam rentang 5–20 → **tetap `4`**
   - Langkah 5 (`0` dtk): `< 5` → **naik menjadi `5`**
   - Langkah 6 (`12` dtk): dalam rentang 5–20 → **tetap `5`**
   - Langkah 7 (`0` dtk): `< 5` → **naik menjadi `6`**
   - Langkah 8 (`32` dtk): `> 20` → **turun menjadi `5`**

2. **Level 7.** Mengapa tanda tangan Anda selalu sama setiap kali program dijalankan, padahal di Level 7 asli berubah-ubah? Mengapa transaksi penipu tidak sah walaupun tanda tangannya valid?

   _Jawaban:_
   Tanda tangan di sini selalu sama karena: (1) pasangan kunci diturunkan secara deterministik dari hash data pribadi, dan (2) proses penandatanganan menggunakan metode `sign_deterministic` berdasarkan standar **RFC 6979** yang menghitung *nonce* tanda tangan ECDSA secara deterministik dari pesan transaksi dan kunci privat. Sebaliknya, pada Level 7 asli (`sign()` biasa), ECDSA membangkitkan nilai acak *k* baru di setiap eksekusi sehingga menghasilkan tanda tangan yang selalu berubah meskipun pesan dan kuncinya sama.

   Transaksi penipu dinyatakan tidak sah (`transaksi_penipu_sah = False`) meskipun `verifikasi()`-nya bernilai `True` karena fungsi `transaksi_sah()` mengecek **dua syarat**: keabsahan tanda tangan terhadap kunci publik yang diberikan **dan** kecocokan antara `tx["sender"]` dengan alamat yang diturunkan dari kunci publik tersebut. Penipu menandatangani transaksi memakai kunci privatnya sendiri lalu memalsukan `sender` dengan alamat saya (`1f78c68005913bcbab97618d5ad1908b9f7fe032`). Tanda tangannya memang cocok dengan kunci publik si penipu, tetapi alamat dari kunci publik penipu tidak sama dengan `tx["sender"]`, sehingga transaksi tetap ditolak.

3. **Keamanan kunci.** Kunci privat Anda dibuat dari nama, NIM, dan tanggal lahir. Mengapa cara ini SANGAT BERBAHAYA di dunia nyata? Siapa saja yang bisa mencuri dana alamat Anda? (Cari tahu istilah *brain wallet*.)

   _Jawaban:_
   Membuat kunci privat dari data diri sangat berbahaya karena **entropi (tingkat keacakan)-nya sangat rendah** dan mudah ditebak. Dalam dunia kripto, praktik membentuk kunci privat dari frasa atau informasi yang mudah diingat manusia disebut ***brain wallet***. *Brain wallet* sangat rentan terhadap *dictionary attack* dan *brute-force* otomatis oleh bot yang terus memindai blockchain.

   Dengan pola `NIM:NAMA:TANGGAL_LAHIR`, **siapa pun** yang mengetahui atau dapat mengakses biodata dasar saya — seperti teman kuliah, dosen, admin akademik, orang yang melihat KTM/data mahasiswa, maupun penyerang yang memperoleh kebocoran data — dapat langsung menghitung ulang SHA-256 yang sama untuk merekonstruksi kunci privat saya dan menguras seluruh saldo dari alamat `1f78c68005913bcbab97618d5ad1908b9f7fe032`.

4. **Level 8.** Jaringan Anda punya 3 node dan pemenangnya IRAWAN-1 dengan 4 blok terbuang. Jelaskan mengapa node itu menang. Mengapa jaringan Anda sempat tidak sepakat, dan bagaimana blok pemecah seri menyelesaikannya?

   _Jawaban:_
   Setelah 1 blok awal disiarkan oleh `IRAWAN-1` (panjang semua node = 2), terjadi *fork* saat masing-masing node menambang blok pribadi secara terpisah: `IRAWAN-1` menambang 3 blok (panjang 5), `IRAWAN-2` menambang 1 blok (panjang 3), dan `IRAWAN-3` menambang 3 blok (panjang 5).

   Ketika `resolve_conflicts()` pertama dijalankan, `IRAWAN-2` (panjang 3) mengikuti rantai valid lebih panjang pertama yang ditemukannya, yaitu milik `IRAWAN-1` (panjang 5). Namun `IRAWAN-1` dan `IRAWAN-3` memiliki rantai berbeda dengan **panjang sama (5)**. Karena aturan konsensus hanya mengganti rantai jika ada rantai peer yang **lebih panjang** (`>`), bukan sama panjang, keduanya mempertahankan rantainya masing-masing sehingga jaringan sempat tidak sepakat (`[5, 5, 5]`, `sepakat = False`).

   Kondisi seri diselesaikan ketika `IRAWAN-1` menambang dan menyiarkan **1 blok pemecah seri**, menjadikan rantainya (serta `IRAWAN-2`) berpanjang **6**. Saat `resolve_conflicts()` dijalankan ulang, `IRAWAN-3` mengadopsi rantai `IRAWAN-1` karena kini lebih panjang (`6 > 5`), sehingga seluruh node kembali sepakat (`[6, 6, 6]`, `sepakat = True`). `IRAWAN-1` menang karena cabangnya menjadi rantai valid terpanjang, sedangkan **4 blok** dari cabang yang kalah (1 blok dari `IRAWAN-2` dan 3 blok dari `IRAWAN-3`) gugur menjadi blok yatim (*orphan blocks*).

5. **Level 9.** Dengan hadiah awal 32 dan halving setiap 2 blok, berapa batas total suplai jika mining berjalan selamanya? Tunjukkan perhitungannya, lalu kaitkan dengan batas 21 juta Bitcoin.

   _Jawaban:_
   - **Batas deret geometri tak hingga (teoretis kontinu):** Setiap 2 blok hadiah berkurang separuh (`32, 16, 8, 4, ...`):
     $$S_\infty = 2 \times \left(32 + 16 + 8 + 4 + \dots\right) = 2 \times \frac{32}{1 - \frac{1}{2}} = 2 \times 64 = 128$$
   - **Batas aktual pada kode (pembagian bulat `//`):** Karena `hadiah(index)` memakai `32 // 2**k`, setelah `k = 6` (mulai blok ke-13) nilainya menjadi `32 // 64 = 0`, sehingga pencetakan koin berhenti total di:
     $$\text{Total} = 2 \times (32 + 16 + 8 + 4 + 2 + 1) = 2 \times 63 = 126\text{ koin}$$

   **Kaitan dengan Bitcoin:** Bitcoin menerapkan mekanisme deret geometri konvergen yang sama: hadiah awal **50 BTC** dan *halving* setiap **210.000 blok**, menghasilkan batas teoretis $210.000 \times \frac{50}{1 - 1/2} = 21.000.000\text{ BTC}$. Sama seperti pembagian bulat di kode kita yang menyentuh `0`, Bitcoin memiliki unit terkecil **1 Satoshi** ($10^{-8}\text{ BTC}$), sehingga hadiah blok pada akhirnya akan turun menjadi 0 Satoshi dan total suplai Bitcoin berhenti sedikit di bawah **21 juta BTC** untuk menjaga kelangkaan dan mencegah inflasi.

---

## Data verifikasi (JANGAN DIUBAH)

<!-- DATA-VERIFIKASI -->
```json
{
  "tugas": "personal-2 (Level 6-9)",
  "profil": {
    "nama": "IRAWAN LIRA",
    "nim4": "2022",
    "tanggal_lahir": "2003-08-03",
    "kota_asal": "Sorong",
    "hobi": "Skateboard"
  },
  "level6": {
    "data_ditambang": "IRAWAN LIRA|2022|2003-08-03",
    "mining": [
      {
        "difficulty": 1,
        "nonce": 12,
        "hash": "0bd08684b94521fff074ff45b24e52853d7e2643bfb1535305a6c6ae36a43d8a",
        "percobaan": 13,
        "teori": 16
      },
      {
        "difficulty": 2,
        "nonce": 60,
        "hash": "003c8f8e4a3d25ebcb12023dbb8bacce6b285ad0ea8a1388a8e3955a05a3c218",
        "percobaan": 61,
        "teori": 256
      },
      {
        "difficulty": 3,
        "nonce": 14080,
        "hash": "0004c551a972e49c9fffdd50b7bf701f1aba80a4dcb8b210408ecb2b42ed3dfc",
        "percobaan": 14081,
        "teori": 4096
      },
      {
        "difficulty": 4,
        "nonce": 25087,
        "hash": "0000eaa93f22bef3e838dad5456797e52f188e4d3edbe9a982844bfd3496c234",
        "percobaan": 25088,
        "teori": 65536
      }
    ],
    "difficulty_awal": 3,
    "daftar_waktu_detik": [
      8,
      0,
      8,
      8,
      0,
      12,
      0,
      32
    ],
    "target_detik": 10,
    "jejak_difficulty": [
      3,
      4,
      4,
      4,
      5,
      5,
      6,
      5
    ]
  },
  "level7": {
    "kunci_publik_awal": "e2b86ca44657d8b5bb62616430e3ba55",
    "alamat": "1f78c68005913bcbab97618d5ad1908b9f7fe032",
    "transaksi": {
      "sender": "1f78c68005913bcbab97618d5ad1908b9f7fe032",
      "recipient": "TEMAN_A",
      "amount": 3
    },
    "tanda_tangan": "edf2755f6d12ab6f4450713920b9e839135932c85db0c451b7acdb2d2cf425b0fc1de8c86d3bb74fe8fa9fa59b5c84f4c9ebaf17407edbf19c3f9fcc7482a588",
    "tanda_tangan_selalu_sama": true,
    "sah": true,
    "sah_setelah_amount_diubah": false,
    "ttd_penipu_valid_dengan_kuncinya": true,
    "transaksi_penipu_sah": false
  },
  "level8": {
    "jumlah_node": 3,
    "blok_pribadi_per_node": [
      3,
      1,
      3
    ],
    "panjang_saat_fork": [
      5,
      3,
      5
    ],
    "panjang_setelah_resolve": [
      5,
      5,
      5
    ],
    "sepakat_setelah_resolve": false,
    "perlu_pemecah_seri": true,
    "panjang_setelah_pemecah_seri": [
      6,
      6,
      6
    ],
    "sepakat_setelah_pemecah_seri": true,
    "pemenang_fork": "IRAWAN-1",
    "blok_terbuang": 4,
    "hash_ujung": "00bcf9a4bd777f77d37eb988cf542c37e3549f691e038f1a629ab20d2b135e60"
  },
  "level9": {
    "hadiah_awal": 32,
    "interval_halving": 2,
    "hadiah_per_blok": [
      32,
      32,
      16,
      16,
      8,
      8
    ],
    "saldo": {
      "IRAWAN LIRA": 76,
      "TEMAN_A": 17,
      "TEMAN_B": 19
    },
    "total_suplai": 112,
    "belanja_melebihi_saldo_ditolak": true,
    "validasi_ekonomi": true,
    "hash_ujung": "00f6d0d90835ff0de35b8750f8e2851e80f4f036228f22390efcaf0d704d0aaf",
    "validasi_setelah_hadiah_dicurangi": false
  },
  "kode_verifikasi": "A7336669EF5C"
}
```
