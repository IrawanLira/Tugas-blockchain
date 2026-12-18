# Laporan Tugas Personal Blockchain Level 1–5

- **Nama:** IRAWAN LIRA
- **NIM (4 digit terakhir):** 2022
- **Dibuat:** 2026-10-16 15:14  (waktu proses 18.0 detik)
- **Kode verifikasi:** `80302E05378F`

> Bagian hasil dibuat otomatis. Jangan diubah: dosen menghitung ulang semua angka dari data Anda.
> Isi bagian **Analisis** dengan kata-kata Anda sendiri.

## Level 1 — Hash data pribadi

| Hasil | Nilai |
|---|---|
| SHA-256 nama | `25bd14ae0ae19c97250183a4d3dd0ba3c5724717334f8d7c13227ff8819a8dd3` |
| hash_dict profil | `f1a229c9e0537fbf191bb54cda7660a1c32ad6c043c1d4feebdfef6b91d9fedb` |
| hash_dict profil (urutan key dibalik) | `f1a229c9e0537fbf191bb54cda7660a1c32ad6c043c1d4feebdfef6b91d9fedb` |
| Bit berubah: tanggal lahir vs tanggal lahir + 1 hari | 51.17% |
| ID mahasiswa (Modifikasi 1) | `026cb3a9` |

## Level 2 — Blockchain personal

- Proof genesis: **2022** (dari NIM)
- Proof blok 2, 3, 4: **26096, 205602, 11562**
- Pemilik setiap blok: `026cb3a9`
- Rantai valid: True

## Level 3 — Pemalsuan data pribadi

- Posisi yang dipalsukan: **3**
- Data asli: `IRAWAN LIRA hobi Skateboard`
- Data palsu: `IRAWAN LIRA hobi Skateboard (DIPALSUKAN)`
- Valid sebelum dipalsukan: True
- Tautan putus di indeks: **4**
- Valid setelah dipalsukan: **False**
- Valid setelah disambung ulang: **True**

## Level 4 — Transaksi dari data pribadi

| Blok | Pengirim | Penerima | Jumlah |
|---|---|---|---|
| 2 | IRAWAN LIRA | TEMAN_A | 3 |
| 2 | TEMAN_A | IRAWAN LIRA | 8 |
| 3 | IRAWAN LIRA | DOSEN | 23 |

- Ringkasan saldo (Modifikasi 4): masuk **8**, keluar **26**, bersih **-18**
- Kirim ke diri sendiri ditolak: True
- Amount 0 ditolak: True

## Level 5 — Proof of Work dengan nonce (deterministik)

| Blok | Nonce | Hash |
|---|---|---|
| 0 | 194264 | `0000029438cdb3559a68b236…` |
| 1 | 111033 | `0000c6de1aa7848147c09b1c…` |
| 2 | 98267 | `00001d60d1f4afb3016a5d1d…` |
| 3 | 54793 | `00006f629de3367ce0d538d6…` |

- Valid: True → setelah blok 1 dipalsukan: **False**
- Percobaan hash untuk menambang ulang blok 1–3: **261.992**
- Valid setelah ditambang ulang: True

Choirul Anam Fottymumu 202355202104
4. **Level 4.** Jelaskan dari mana angka masuk 8, keluar 26, dan bersih -18 berasal. Mengapa transaksi ke diri sendiri perlu ditolak?

   _Jawaban:_
   Angka transaksi tersebut dihitung secara otomatis berdasarkan tanggal lahir (`2003-08-03`) dan 4 digit akhir NIM saya (`2022`):
   - Transaksi 1: `IRAWAN LIRA` mengirim ke `TEMAN_A` sebesar **3** (diambil dari tanggal lahir: 3).
   - Transaksi 2: `TEMAN_A` mengirim ke `IRAWAN LIRA` sebesar **8** (diambil dari bulan lahir: Agustus / bulan 8).
   - Transaksi 3: `IRAWAN LIRA` mengirim ke `DOSEN` sebesar **23** (diambil dari rumus `int(nim4) % 50 + 1` = `2022 % 50 + 1` = `22 + 1` = 23).
   
   Dari ketiga transaksi di atas, ringkasan saldo untuk akun saya adalah:
   - **Masuk**: 8 (hanya menerima dari Transaksi 2).
   - **Keluar**: 3 + 23 = 26 (mengirim pada Transaksi 1 dan Transaksi 3).
   - **Bersih**: Masuk - Keluar = 8 - 26 = **-18**.
   
   Transaksi ke diri sendiri (`sender == recipient`) wajib ditolak karena:
   1. Transaksi tersebut tidak memiliki nilai ekonomi riil (*zero net value*).
   2. Menghindari praktik manipulasi seperti *wash trading* (menciptakan ilusi volume transaksi tinggi palsu pada jaringan).
   3. Mencegah pemborosan ruang blok (*state bloat*) dan *spamming mempool*, di mana blok blockchain bisa dipenuhi transaksi tak berguna yang membebani jaringan serta menghabiskan gas fee/biaya transaksi tanpa tujuan yang jelas.

5. **Level 5.** Penyerang butuh 261.992 percobaan hash untuk memalsukan rantai Anda. Mengapa nonce Anda selalu sama setiap kali program dijalankan, padahal di demo Level 5 asli nonce berubah-ubah?

   _Jawaban:_
   Nonce selalu sama di setiap kali program dijalankan karena kelas `BlockchainDeterministik` tidak lagi menggunakan jam dinamis komputer (`datetime.now()`), melainkan menggunakan tanggal lahir statis (`2003-08-03` untuk genesis dan `2003-08-03 #index` untuk blok-blok berikutnya). Karena seluruh data masukan blok (indeks, timestamp, daftar transaksi, dan `previous_hash`) bersifat statis, serta iterasi pencarian nonce selalu dimulai dari angka 0, maka algoritma Proof of Work akan selalu menguji urutan string yang sama persis dan menemukan nilai nonce yang identik di setiap eksekusi. Pada demo asli Level 5, nonce selalu berubah karena `datetime.now()` terus berubah hingga orde mikrodetik saat blok dibuat.
   
   Jumlah 261.992 percobaan hash mencerminkan biaya komputasi yang harus dikeluarkan penyerang untuk menambang ulang (*re-mine*) blok 1, blok 2, dan blok 3 setelah mengubah isi transaksi pada blok 1. Karena di Level 5 hash blok mencakup seluruh isi data blok beserta nonce-nya, mengubah satu blok akan membatalkan hash semua blok setelahnya. Penyerang terpaksa mengulang proses Proof of Work untuk seluruh blok berikutnya secara berurutan, membuktikan bahwa komputasi PoW memberikan proteksi nyata terhadap pengubahan data historis.

6. **Etika data.** Anda baru saja menyimpan nama dan tanggal lahir di dalam blockchain. Jika ini blockchain publik, apa risikonya? Kaitkan dengan sifat immutability dan UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi, terutama hak untuk menghapus data.

   _Jawaban:_
   Risiko utama menyimpan nama lengkap dan tanggal lahir di blockchain publik adalah ancaman privasi dan keamanan identitas. Karena blockchain publik bersifat transparan dan dapat dibaca oleh siapa saja di seluruh dunia tanpa kontrol akses, data tersebut rentan disalahgunakan untuk pencurian identitas (*identity theft*), penipuan berbasis rekayasa sosial (*social engineering*), *doxxing*, dan profiling data tanpa izin subjek data.
   
   Hal ini berbenturan langsung dengan sifat dasar blockchain yaitu **immutability** (data kekal, tidak dapat diubah maupun dihapus). Menurut **UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP)** (khususnya Pasal 8 dan Pasal 43), subjek data pribadi memiliki hak untuk menarik persetujuan pemrosesan dan **hak untuk meminta penghapusan atau pemusnahan data pribadinya (*right to erasure / right to be forgotten*)**. 
   
   Jika data pribadi disimpan langsung secara mentah (*plaintext*) di atas blockchain publik, pengendali data secara teknis **mustahil** memenuhi hak penghapusan tersebut karena menghapus data pada satu blok akan merusak rantai hash blockchain. Oleh sebab itu, praktik terbaik dalam arsitektur sistem adalah menerapkan prinsip *Privacy by Design*: data pribadi harus selalu disimpan di database privat *off-chain*, sedangkan blockchain hanya menyimpan referensi abstrak atau bukti kriptografis satu arah (seperti *zero-knowledge proof* atau *hash pointer*) yang tidak dapat dibalik menjadi data pribadi asli.

---

## Data verifikasi (JANGAN DIUBAH)

<!-- DATA-VERIFIKASI -->
```json
{
  "profil": {
    "nama": "IRAWAN LIRA",
    "nim4": "2022",
    "tanggal_lahir": "2003-08-03",
    "kota_asal": "Sorong",
    "hobi": "Skateboard"
  },
  "level1": {
    "hash_nama": "25bd14ae0ae19c97250183a4d3dd0ba3c5724717334f8d7c13227ff8819a8dd3",
    "hash_profil": "f1a229c9e0537fbf191bb54cda7660a1c32ad6c043c1d4feebdfef6b91d9fedb",
    "hash_profil_urutan_terbalik": "f1a229c9e0537fbf191bb54cda7660a1c32ad6c043c1d4feebdfef6b91d9fedb",
    "avalanche_tanggal_persen": 51.17,
    "id_mahasiswa": "026cb3a9"
  },
  "level2": {
    "proof_genesis": 2022,
    "proof_blok": [
      26096,
      205602,
      11562
    ],
    "pemilik_semua_blok": [
      "026cb3a9"
    ],
    "valid": true
  },
  "level3": {
    "posisi_dipalsukan": 3,
    "data_asli": "IRAWAN LIRA hobi Skateboard",
    "data_palsu": "IRAWAN LIRA hobi Skateboard (DIPALSUKAN)",
    "valid_asli": true,
    "tautan_putus_di": 4,
    "valid_setelah_dipalsukan": false,
    "valid_setelah_disambung_ulang": true
  },
  "level4": {
    "riwayat": [
      [
        2,
        {
          "sender": "IRAWAN LIRA",
          "recipient": "TEMAN_A",
          "amount": 3
        }
      ],
      [
        2,
        {
          "sender": "TEMAN_A",
          "recipient": "IRAWAN LIRA",
          "amount": 8
        }
      ],
      [
        3,
        {
          "sender": "IRAWAN LIRA",
          "recipient": "DOSEN",
          "amount": 23
        }
      ]
    ],
    "ringkasan_saldo": {
      "masuk": 8,
      "keluar": 26,
      "bersih": -18
    },
    "kirim_ke_diri_sendiri_ditolak": true,
    "amount_nol_ditolak": true,
    "jumlah_blok": 3
  },
  "level5": {
    "nonce": [
      194264,
      111033,
      98267,
      54793
    ],
    "hash": [
      "0000029438cdb3559a68b236c85830cc5d7338d51adcce792290e952a94b971c",
      "0000c6de1aa7848147c09b1c1e5a5c1009f4635e429e11f4777fc5a744c9e46f",
      "00001d60d1f4afb3016a5d1dbb332e2d8c4edcf273f761fa249faffc94d47c48",
      "00006f629de3367ce0d538d6455df07d00134eeb41adbc4d171989f6d87513d2"
    ],
    "valid": true,
    "valid_setelah_dipalsukan": false,
    "percobaan_tambang_ulang": 261992,
    "valid_setelah_tambang_ulang": true
  },
  "kode_verifikasi": "80302E05378F"
}
```
