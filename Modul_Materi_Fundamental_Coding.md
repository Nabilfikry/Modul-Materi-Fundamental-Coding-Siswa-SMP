# 🖥️ MODUL FUNDAMENTAL CODING
### *Untuk Pelajar SMP — Belajar Coding itu Seru!*

> **"Coding bukan sihir. Ini cuma cara kamu ngobrol sama komputer."**

---

## 📋 DAFTAR ISI

| Bab | Topik | Halaman |
|-----|-------|---------|
| 1 | Masuk ke Dunia Coding & Computational Thinking | 3 |
| 2 | Urutan & Perulangan — Dasar Logika | 15 |
| 3 | Percabangan — Logika Jika–Maka | 24 |
| 4 | Variabel — Penyimpanan Data | 33 |
| 5 | Debugging — Mencari & Memperbaiki Kesalahan | 42 |

---

## 🗺️ ALUR BELAJARMU

```
🌍 Pengenalan  →  🧠 Cara Berpikir  →  📝 Algoritma
      ↓
🔀 Logika (Urutan, Percabangan, Perulangan)
      ↓
📦 Data & Variabel  →  🔍 Debugging
```

---
---

# BAB 1
# 🌍 Masuk ke Dunia Coding & Computational Thinking

> *"Setiap aplikasi di HP kamu, setiap game yang kamu mainkan — semuanya dimulai dari seseorang yang duduk dan mulai menulis kode."*

---

## 1.1 Apa itu Coding?

Bayangkan kamu punya robot pelayan di rumah.  
Robot itu **tidak bisa menebak keinginanmu**.  
Kamu harus memberi tahu **setiap langkah dengan jelas**.

> **"Ambilkan minum dong."** ❌ *(Robot bingung — minum apa? Di mana? Gimana caranya?)*

> **"Pergi ke dapur → Buka kulkas → Ambil botol air → Tutup kulkas → Bawa ke sini."** ✅

**Itulah coding.**  
Coding adalah cara kita **memberikan instruksi kepada komputer** agar komputer tahu persis apa yang harus dilakukan, langkah demi langkah.

[gambar ilustrasi robot menerima instruksi langkah demi langkah dari seorang anak, dengan balon teks berisi perintah yang jelas dan terurut]

---

### 🤔 Tapi tunggu — komputer itu pintar kan?

**Tidak.** Komputer sebenarnya sangat *bodoh* — tapi sangat *cepat* dan *patuh*.

| Manusia | Komputer |
|---------|----------|
| Bisa menebak maksud | Tidak bisa menebak sama sekali |
| Bisa berinisiatif | Hanya mengikuti instruksi |
| Lambat tapi fleksibel | Sangat cepat tapi kaku |
| Bisa salah ingat | Tidak pernah salah hitung |

Komputer hanya melakukan **persis apa yang diperintahkan**.  
Kalau instruksinya salah → hasilnya salah.  
Kalau instruksinya benar → hasilnya sempurna, jutaan kali berturut-turut!

---

## 1.2 Analogi Coding: Resep Masakan 🍳

Coding itu mirip banget sama **resep masakan**.

```
RESEP: Telur Goreng

Bahan: 1 butir telur, minyak, garam

Langkah:
1. Nyalakan kompor
2. Tuang minyak ke wajan
3. Tunggu sampai minyak panas
4. Pecahkan telur ke wajan
5. Taburi garam secukupnya
6. Tunggu sampai matang
7. Angkat dan sajikan
8. Matikan kompor
```

Kalau kamu skip langkah nomor 1 — kompor belum nyala, telurnya tidak akan matang.  
Kalau kamu balik urutan langkah 2 dan 4 — telur dimasukkan sebelum minyak → wajan lengket, hasilnya berantakan!

**Urutan sangat penting dalam coding.**

[gambar komik dua panel: panel kiri menunjukkan langkah memasak yang benar dengan hasil telur goreng sempurna, panel kanan menunjukkan urutan yang salah dengan hasil gosong dan berantakan]

---

## 1.3 Kenapa Coding Penting di Era Digital? 🚀

Coba hitung — dalam 1 hari, berapa kali kamu pakai teknologi?

- ✅ Buka HP (ada kode di baliknya)
- ✅ Nonton YouTube (kode menjalankan video)
- ✅ Main game (kode menggerakkan karakter)
- ✅ Chat teman (kode mengirim pesanmu)
- ✅ Google Maps (kode menghitung rute tercepat)

**Coding ada di mana-mana.** Dan orang yang bisa coding adalah orang yang **menciptakan** teknologi itu — bukan sekadar menggunakannya.

> 💡 **Fun Fact:** Rata-rata HP Android berjalan dengan lebih dari **12 juta baris kode**!

---

## 1.4 Computational Thinking — Cara Berpikir seperti Programmer 🧠

Sebelum menulis kode, programmer harus **berpikir dengan cara tertentu**.  
Cara berpikir ini disebut **Computational Thinking** — dan kamu bisa melatihnya!

Ada **4 keterampilan utama**:

---

### 🧩 1. Dekomposisi — Pecah Masalah Besar

**Dekomposisi** = memecah masalah besar menjadi bagian-bagian kecil yang lebih mudah diselesaikan.

**Contoh:** Kamu diminta membuat website sekolah.

Masalah besarnya terasa menakutkan!  
Tapi kalau dipecah:

```
Website Sekolah
├── Halaman Beranda
│   ├── Logo & nama sekolah
│   ├── Menu navigasi
│   └── Berita terbaru
├── Halaman Profil
├── Halaman Kontak
└── Halaman Galeri
```

Tiba-tiba jadi kelihatan lebih mudah! Kerjakan satu per satu.

[gambar ilustrasi puzzle besar yang dipecah menjadi potongan-potongan kecil, masing-masing potongan bertuliskan bagian dari sebuah proyek]

---

### 🔍 2. Pengenalan Pola — Temukan Kesamaan

**Pengenalan pola** = mencari kesamaan atau tren dalam masalah.

**Contoh:** Kamu diminta membuat daftar nilai 30 siswa.

Alih-alih menulis kode untuk setiap siswa satu per satu, kamu menyadari:  
*"Oh, prosesnya sama untuk semua siswa — tinggal diulang 30 kali!"*

Itulah pengenalan pola → hemat waktu, hemat kode!

---

### 🎯 3. Abstraksi — Fokus pada yang Penting

**Abstraksi** = mengabaikan detail yang tidak perlu, fokus pada hal penting.

**Contoh:** Kamu membuat game lari.

Detail yang **penting**: posisi karakter, rintangan, skor  
Detail yang **tidak penting** untuk sekarang: warna sepatu karakter, bentuk awan di latar belakang

Abstraksi membantu kamu tidak tenggelam dalam hal-hal kecil.

---

### 📋 4. Berpikir Algoritmik — Buat Langkah-langkah

**Berpikir algoritmik** = menyusun langkah-langkah yang jelas dan berurutan untuk menyelesaikan masalah.

**Contoh:** Algoritma "Login ke Instagram"

```
1. Buka aplikasi Instagram
2. Tap "Log In"
3. Masukkan username
4. Masukkan password
5. Tap tombol "Log In"
6. JIKA password benar → masuk ke beranda
   JIKA password salah → tampilkan pesan error
```

---

## 1.5 Apa itu Algoritma? 📝

**Algoritma** adalah **kumpulan instruksi yang jelas, berurutan, dan terbatas** untuk menyelesaikan suatu masalah.

Syarat algoritma yang baik:
- ✅ **Jelas** — tidak ambigu
- ✅ **Berurutan** — ada urutan yang logis
- ✅ **Terbatas** — ada titik akhirnya
- ✅ **Efektif** — benar-benar menyelesaikan masalah

[gambar flowchart sederhana yang menggambarkan algoritma mencari angka terbesar dari tiga angka, dengan kotak-kotak berwarna dan panah yang jelas]

---

## 1.6 Konsep Urutan (Sequence) dalam Instruksi

Dalam dunia coding, komputer membaca instruksi dari **atas ke bawah**, **satu per satu**, **tidak ada yang dilewati**.

```
Instruksi 1  ← dikerjakan pertama
Instruksi 2  ← dikerjakan kedua
Instruksi 3  ← dikerjakan ketiga
...
```

**Contoh nyata — menyalakan laptop:**

```
1. Tekan tombol power
2. Tunggu loading
3. Masukkan password
4. Klik Enter
5. Desktop muncul
```

Tidak mungkin langkah 5 terjadi sebelum langkah 1!

---

## 🎯 Rangkuman Bab 1

| Konsep | Artinya |
|--------|---------|
| Coding | Memberikan instruksi kepada komputer |
| Komputer | Patuh tapi tidak bisa berpikir sendiri |
| Dekomposisi | Pecah masalah besar jadi kecil-kecil |
| Pengenalan Pola | Temukan kesamaan untuk efisiensi |
| Abstraksi | Fokus pada hal yang penting |
| Algoritma | Langkah-langkah jelas untuk selesaikan masalah |
| Sequence | Instruksi dijalankan berurutan dari atas ke bawah |

---

## 🏋️ Latihan Bab 1

**Latihan 1 — Buat Algoritma Harianmu**  
Tuliskan algoritma untuk salah satu kegiatan berikut (minimal 6 langkah):
- Cara menyiapkan tas sekolah
- Cara membuat mie instan
- Cara transfer pulsa ke teman

**Latihan 2 — Dekomposisi**  
Pecah masalah berikut menjadi bagian-bagian kecil:  
*"Membuat video pendek untuk diunggah ke media sosial"*

**Latihan 3 — Temukan Kesalahan Urutan**  
Urutan di bawah ini ada yang salah. Temukan dan perbaiki!

```
1. Ambil gelas
2. Minum air
3. Tuang air ke gelas
4. Buka keran
```

---
---

# BAB 2
# 🔁 Urutan & Perulangan — Dasar Logika

> *"Kalau kamu bisa menyuruh komputer melakukan sesuatu 1000 kali tanpa bosan — kamu sudah berpikir seperti programmer."*

---

## 2.1 Urutan Instruksi (Sequence) — Review & Lebih Dalam

Kita sudah tahu: komputer menjalankan instruksi **satu per satu dari atas ke bawah**.

Tapi apa jadinya kalau urutan itu **salah**?

---

## 2.2 Dampak Kesalahan Urutan 💥

**Contoh drama nyata:**

```
Algoritma Mandi yang SALAH:
1. Keringkan badan dengan handuk
2. Masuk kamar mandi
3. Nyalakan shower
4. Mandi
5. Matikan shower
```

Apa yang terjadi? Kamu mengeringkan badan **sebelum mandi** — tidak masuk akal!

Urutan yang benar:
```
1. Masuk kamar mandi
2. Nyalakan shower
3. Mandi
4. Matikan shower
5. Keringkan badan dengan handuk
```

**Dalam coding, kesalahan urutan = program rusak atau hasil yang salah.**

[gambar komik strip 4 panel yang lucu: seseorang melakukan urutan mandi yang salah — panel 1 mengelap badan, panel 2 baru masuk kamar mandi dan basah lagi, panel 3 bingung, panel 4 ekspresi "oh no"]

---

### 🧪 Eksperimen Mental

Perhatikan dua versi program ini:

**Versi A:**
```
skor = 0
skor = skor + 10
tampilkan skor
```
*Hasil: 10* ✅

**Versi B:**
```
tampilkan skor
skor = 0
skor = skor + 10
```
*Hasil: Error! (skor belum ada waktu ditampilkan)* ❌

Urutan yang berbeda → hasil yang berbeda!

---

## 2.3 Konsep Perulangan (Looping) 🔄

Bayangkan kamu disuruh menulis di papan tulis:

> *"Saya tidak akan tidur di kelas"* sebanyak **100 kali**.

Cara manual: tulis satu per satu... melelahkan!

Cara cerdas: *"Tolong tulis kalimat ini 100 kali."*

**Itulah konsep perulangan (loop) dalam coding.**

Daripada menulis instruksi yang sama berkali-kali, kita cukup bilang:  
*"Lakukan ini sebanyak X kali"* atau *"Lakukan ini selama kondisi tertentu terpenuhi."*

[gambar ilustrasi panah melingkar (loop) dengan counter yang menunjukkan angka 1, 2, 3... hingga 100, di tengahnya ada tulisan "kerjakan instruksi ini"]

---

## 2.4 Jenis Perulangan Sederhana

### 🔢 Tipe 1: Ulangi Beberapa Kali (Counted Loop)

Digunakan ketika kamu **sudah tahu berapa kali** perulangan terjadi.

**Contoh kehidupan nyata:**
- Lakukan push-up **10 kali**
- Cetak undangan untuk **50 orang**
- Kirim pengingat ke **semua 30 siswa**

**Contoh dalam pseudocode (bahasa setengah kode):**

```
ULANGI 5 KALI:
    Cetak "Selamat pagi!"

Output:
Selamat pagi!
Selamat pagi!
Selamat pagi!
Selamat pagi!
Selamat pagi!
```

Bayangkan tanpa loop — kamu harus menulis `Cetak "Selamat pagi!"` sebanyak 5 baris!  
Kalau 5 juta kali? Mustahil tanpa loop!

---

### ♾️ Tipe 2: Ulangi Terus-menerus (Conditional Loop)

Digunakan ketika perulangan terjadi **sampai suatu kondisi terpenuhi** — kamu tidak tahu pasti berapa kali.

**Contoh kehidupan nyata:**
- Aduk adonan **sampai kalis**
- Tunggu antrian **sampai nomor kamu dipanggil**
- Isi formulir **sampai semua kolom terisi**

**Contoh dalam pseudocode:**

```
SELAMA baterai > 0%:
    Gunakan HP seperti biasa

KETIKA baterai = 0%:
    HP mati otomatis
```

Kamu tidak tahu pasti jam berapa HP akan mati — tergantung pemakaian. Tapi kondisi berhentinya jelas!

[gambar diagram dua jenis loop: kiri adalah "counted loop" dengan kotak loop bertuliskan "5x" dan panah berputar, kanan adalah "conditional loop" dengan kotak kondisi "apakah kondisi terpenuhi?" dan dua panah: Ya (keluar loop) dan Tidak (kembali ke loop)]

---

### ⚠️ Awas: Infinite Loop!

Kalau kondisi berhentinya **tidak pernah terpenuhi** → program berjalan selamanya! Ini disebut **infinite loop** — salah satu bug paling klasik!

**Contoh infinite loop yang berbahaya:**

```
SELAMA 1 = 1:        ← 1 selalu sama dengan 1, jadi tidak pernah berhenti!
    Cetak "Halo"

Output:
Halo
Halo
Halo
Halo
... (selamanya, sampai komputer crash!)
```

> 💡 **Tips:** Pastikan selalu ada kondisi yang bisa membuat loop berhenti!

---

## 🎯 Rangkuman Bab 2

| Konsep | Penjelasan |
|--------|------------|
| Sequence | Instruksi dijalankan berurutan — urutan salah = hasil salah |
| Loop / Perulangan | Menjalankan instruksi yang sama berkali-kali |
| Counted Loop | Pengulangan sejumlah tertentu (misal: 10 kali) |
| Conditional Loop | Pengulangan sampai kondisi terpenuhi |
| Infinite Loop | Loop yang tidak pernah berhenti — ini BUG! |

---

## 🏋️ Latihan Bab 2

**Latihan 1 — Urutkan dengan Benar**  
Urutkan langkah-langkah berikut dengan benar:

```
A. Ketik pesan
B. Buka aplikasi chat
C. Tekan tombol kirim
D. Cari nama teman
E. Tap icon aplikasi di HP
```

**Latihan 2 — Tulis Pseudocode Loop**  
Tulis pseudocode untuk:
1. Mencetak angka 1 sampai 10
2. Menyanyikan "Selamat Ulang Tahun" 3 kali untuk 3 teman berbeda

**Latihan 3 — Temukan Infinite Loop**  
Pseudocode mana yang akan menjadi infinite loop? Mengapa?

```
Program A:             Program B:
nilai = 0              nilai = 100
SELAMA nilai < 10:     SELAMA nilai > 0:
    nilai = nilai + 1      tampilkan nilai
                           nilai = nilai - 10
```

---
---

# BAB 3
# 🔀 Percabangan — Logika Jika–Maka

> *"Hidup penuh dengan pilihan. Coding juga. Di sinilah program mulai 'berpikir'."*

---

## 3.1 Pengertian Percabangan (Conditionals)

Sejauh ini, program kita berjalan **lurus** — satu arah, tidak ada pilihan.

Tapi di dunia nyata, banyak situasi yang bergantung pada **kondisi**:

- **Jika** hujan → bawa payung
- **Jika** lapar → makan
- **Jika** nilai ≥ 75 → lulus

Inilah yang disebut **percabangan** atau **conditional** — program akan mengambil **jalur yang berbeda** tergantung kondisi yang ada.

[gambar ilustrasi persimpangan jalan dengan dua arah: satu tanda bertuliskan "Jika Hujan" mengarah ke payung, satu tanda bertuliskan "Jika Cerah" mengarah ke matahari]

---

## 3.2 Logika Sebab–Akibat ⚡

Sebelum coding, kita sudah pakai logika ini setiap hari:

| Kondisi (Sebab) | Akibat |
|-----------------|--------|
| Alarm berbunyi | Bangun tidur |
| Lampu merah | Berhenti |
| HP baterai habis | Colok charger |
| Ujian besok | Belajar malam ini |

Dalam coding, kita menulis logika ini dengan **sangat presisi**.

---

## 3.3 Bentuk Dasar: IF (Jika)

Bentuk paling sederhana: **lakukan sesuatu HANYA JIKA kondisi terpenuhi**.

**Struktur:**
```
JIKA [kondisi] MAKA:
    [instruksi yang dijalankan]
```

**Contoh:**
```
JIKA nilai >= 75 MAKA:
    Tampilkan "Selamat, kamu lulus!"
```

Apa yang terjadi kalau nilai = 80? → Muncul pesan "Selamat, kamu lulus!"  
Apa yang terjadi kalau nilai = 60? → Tidak ada yang terjadi. Program lanjut.

[gambar flowchart dengan kotak berlian (diamond) di tengah bertuliskan "nilai >= 75?", panah "Ya" menuju kotak "Tampilkan Selamat", panah "Tidak" langsung menuju ke akhir]

---

## 3.4 Bentuk IF–ELSE (Jika–Maka–Kalau Tidak)

Seringkali kita ingin melakukan **satu hal jika kondisi terpenuhi, dan hal lain jika tidak**.

**Struktur:**
```
JIKA [kondisi] MAKA:
    [instruksi kalau kondisi BENAR]
KALAU TIDAK:
    [instruksi kalau kondisi SALAH]
```

**Contoh 1 — Nilai:**
```
JIKA nilai >= 75 MAKA:
    Tampilkan "LULUS"
KALAU TIDAK:
    Tampilkan "REMIDI"
```

**Contoh 2 — Game:**
```
JIKA nyawa_pemain > 0 MAKA:
    Lanjutkan permainan
KALAU TIDAK:
    Tampilkan layar "GAME OVER"
```

**Contoh 3 — Login:**
```
JIKA password_benar MAKA:
    Buka halaman utama
KALAU TIDAK:
    Tampilkan "Password salah, coba lagi"
```

[gambar flowchart lengkap dengan diamond "kondisi?", dua panah keluar: "Ya" ke kotak aksi A, "Tidak" ke kotak aksi B, keduanya bertemu di kotak "lanjut" di bawah]

---

## 3.5 Percabangan Bertingkat (Nested IF)

Kadang kondisinya lebih dari dua kemungkinan. Kita bisa "menumpuk" percabangan:

**Contoh — Kategori Nilai:**
```
JIKA nilai >= 90 MAKA:
    Tampilkan "A — Istimewa!"
KALAU TIDAK, JIKA nilai >= 80 MAKA:
    Tampilkan "B — Bagus!"
KALAU TIDAK, JIKA nilai >= 70 MAKA:
    Tampilkan "C — Cukup"
KALAU TIDAK:
    Tampilkan "D — Perlu belajar lebih keras"
```

Program akan mengecek kondisi **dari atas ke bawah** dan berhenti di kondisi pertama yang terpenuhi.

---

### 🎮 Mini Simulasi — Sistem Pintu Otomatis

```
JIKA kartu_ID valid DAN jam_kerja MAKA:
    Buka pintu
    Rekam waktu masuk
KALAU TIDAK, JIKA kartu_ID valid MAKA:
    Tampilkan "Di luar jam kerja"
KALAU TIDAK:
    Tampilkan "AKSES DITOLAK"
    Kirim notifikasi ke security
```

Lihat bagaimana percabangan bisa menciptakan sistem yang **cerdas**!

---

## 🎯 Rangkuman Bab 3

| Konsep | Penjelasan |
|--------|------------|
| Percabangan | Program mengambil jalur berbeda sesuai kondisi |
| IF | Jalankan instruksi HANYA jika kondisi terpenuhi |
| IF-ELSE | Pilihan antara dua jalur (kondisi terpenuhi / tidak) |
| Nested IF | Percabangan bertingkat untuk banyak kemungkinan |

---

## 🏋️ Latihan Bab 3

**Latihan 1 — Terjemahkan ke Kehidupan Nyata**  
Buat 3 contoh IF–ELSE dari kehidupan sehari-harimu (bukan dari modul ini)!

**Latihan 2 — Tulis Pseudocode**  
Tulis pseudocode untuk:
- Sistem lampu lalu lintas (merah/kuning/hijau)
- Rekomendasi baju berdasarkan cuaca

**Latihan 3 — Debug Percabangan Ini**  
Apa yang salah dari kode berikut? Perbaiki!

```
JIKA suhu > 35 MAKA:
    Tampilkan "Cuaca sejuk"
KALAU TIDAK:
    Tampilkan "Cuaca sangat panas"
```

---
---

# BAB 4
# 📦 Variabel — Penyimpanan Data

> *"Komputer tanpa variabel seperti matematika tanpa angka — tidak bisa menghitung apa-apa."*

---

## 4.1 Pengertian Data

**Data** adalah informasi yang bisa disimpan dan diolah oleh komputer.

Contoh data di sekitar kita:
- Nama kamu → data teks
- Nilaimu di matematika → data angka
- Apakah kamu hadir hari ini → data ya/tidak
- Foto profil → data gambar

Komputer menyimpan semua ini dalam **memori** — dan untuk mengaksesnya, kita butuh **variabel**.

---

## 4.2 Variabel — Kotak Penyimpanan Data 📫

Bayangkan komputer punya rak dengan banyak **kotak berlabel**.

Setiap kotak punya:
- **Nama label** → nama variabel (untuk mengidentifikasi)
- **Isi** → nilai yang disimpan

[gambar ilustrasi rak dengan beberapa kotak berlabel: kotak pertama bertuliskan "nama" berisi "Budi", kotak kedua "nilai" berisi "85", kotak ketiga "sudah_makan" berisi "Ya", kotak keempat kosong dan bertanda tanya]

**Cara membuat variabel:**
```
nama = "Budi"
nilai = 85
sudah_makan = True
jumlah_apel = 0
```

Sekarang komputer tahu:
- Ada kotak bernama `nama` yang berisi teks "Budi"
- Ada kotak bernama `nilai` yang berisi angka 85
- Ada kotak bernama `sudah_makan` yang berisi nilai benar/salah

---

## 4.3 Perubahan Nilai Variabel

Keistimewaan variabel: **nilainya bisa berubah!**

*(Makanya disebut "vari-abel" — bisa bervariasi)*

```
skor = 0              ← skor dimulai dari 0

skor = skor + 10      ← pemain dapat poin
                         skor sekarang = 10

skor = skor + 50      ← dapat bonus besar!
                         skor sekarang = 60

skor = skor - 20      ← kena penalti
                         skor sekarang = 40
```

[gambar animasi statis: kotak "skor" yang nilainya berubah dari 0 → 10 → 60 → 40, dengan panah dan keterangan di setiap perubahan]

---

## 4.4 Jenis-jenis Data dalam Variabel

| Jenis | Contoh | Kegunaan |
|-------|--------|----------|
| Angka Bulat (Integer) | 10, -5, 1000 | Skor, jumlah, umur |
| Angka Desimal (Float) | 3.14, 9.8, 85.5 | Nilai, harga, suhu |
| Teks (String) | "Halo", "Budi" | Nama, pesan, alamat |
| Benar/Salah (Boolean) | True, False | Status, kondisi |

---

## 4.5 Contoh Penggunaan Sederhana

### 🎮 Game Score Tracker
```
nama_pemain = "Aditya"
skor = 0
nyawa = 3
level = 1

Tampilkan "Pemain: " + nama_pemain
Tampilkan "Skor: " + skor
Tampilkan "Nyawa: " + nyawa

← pemain mengalahkan musuh
skor = skor + 100

← pemain naik level
level = level + 1

Tampilkan "Level baru: " + level
Tampilkan "Skor terkini: " + skor
```

---

### 📊 Kalkulator Nilai Rata-rata
```
nilai_matematika = 85
nilai_ipa = 90
nilai_bahasa = 78

total = nilai_matematika + nilai_ipa + nilai_bahasa
rata_rata = total / 3

Tampilkan "Nilai rata-rata: " + rata_rata
```

---

### 🛒 Keranjang Belanja Sederhana
```
harga_buku = 25000
harga_pensil = 5000
jumlah_buku = 2
jumlah_pensil = 3

total_buku = harga_buku * jumlah_buku
total_pensil = harga_pensil * jumlah_pensil
total_bayar = total_buku + total_pensil

Tampilkan "Total yang harus dibayar: Rp" + total_bayar
```

---

## 4.6 Aturan Penamaan Variabel

Tidak sembarang nama boleh digunakan! Ada aturannya:

✅ **Boleh:**
- `nama_siswa` (huruf, angka, underscore)
- `skor1`, `nilai_akhir`, `totalHarga`

❌ **Tidak boleh:**
- `1nama` (mulai dengan angka)
- `nilai siswa` (ada spasi)
- `harga!` (ada karakter khusus)

> 💡 **Tips Naming:** Gunakan nama yang **deskriptif** — `nilai_matematika` jauh lebih jelas dari sekedar `x` atau `a`!

---

## 🎯 Rangkuman Bab 4

| Konsep | Penjelasan |
|--------|------------|
| Data | Informasi yang bisa disimpan komputer |
| Variabel | Kotak berlabel untuk menyimpan data |
| Nilai Variabel | Bisa berubah selama program berjalan |
| Tipe Data | Integer, Float, String, Boolean |

---

## 🏋️ Latihan Bab 4

**Latihan 1 — Buat Variabel**  
Buat variabel untuk menyimpan informasi tentang dirimu sendiri (minimal 5 variabel dengan tipe yang berbeda-beda)!

**Latihan 2 — Telusuri Nilai**  
Ikuti eksekusi program ini dan catat nilai variabel di setiap langkah:

```
x = 10
y = 5
z = x + y
x = z * 2
y = x - z
Tampilkan x, y, z
```

**Latihan 3 — Buat Program**  
Buat pseudocode program yang menghitung:
- Luas dan keliling persegi panjang
- (Gunakan variabel untuk panjang, lebar, luas, dan keliling)

---
---

# BAB 5
# 🔍 Debugging — Mencari & Memperbaiki Kesalahan

> *"Setiap programmer, dari pemula sampai yang berpengalaman 20 tahun, pasti pernah menghabiskan berjam-jam mencari bug. Itu bukan tanda kamu payah — itu justru tanda kamu programmer asli!"*

---

## 5.1 Apa itu Bug? 🐛

Kenapa kesalahan dalam program disebut **"bug"** (serangga)?

**Ada kisah nyata di balik ini!**

> Pada tahun 1947, komputer pertama bernama Mark II di Harvard mengalami kerusakan. Setelah diselidiki, ditemukan seekor **ngengat yang nyangkut di komponen komputer** — menyebabkan hubungan pendek!
> 
> Insinyur Grace Hopper menempelkan ngengat tersebut di buku catatan dan menulis: *"First actual case of bug being found."*
> 
> Sejak saat itu, kesalahan dalam program disebut **bug**, dan proses mencarinya disebut **debugging**!

[gambar foto atau ilustrasi retro dari buku catatan Grace Hopper tahun 1947 yang menunjukkan ngengat yang ditempel dengan tulisan tangan "First actual bug found"]

---

## 5.2 Apa itu Debugging?

**Debugging** adalah proses **mencari, mengidentifikasi, dan memperbaiki bug** dalam program.

Ini seperti menjadi **detektif program** — kamu harus:
1. Menyadari ada yang tidak beres
2. Mencari letak masalahnya
3. Memahami kenapa itu terjadi
4. Memperbaikinya
5. Memastikan perbaikannya tidak merusak hal lain

> 💡 **Fun Fact:** Programmer profesional menghabiskan rata-rata **50% waktu mereka** untuk debugging! Jadi kemampuan debugging sama pentingnya dengan kemampuan menulis kode.

---

## 5.3 Jenis Kesalahan Sederhana

### 🔴 Tipe 1: Kesalahan Urutan (Sequence Error)

Instruksi yang benar tapi **urutannya salah**.

**Contoh:**
```
PROGRAM YANG SALAH:
1. Tampilkan total
2. harga = 50000
3. jumlah = 3
4. total = harga * jumlah

Output: Error! (total belum dihitung waktu ditampilkan)
```

```
PROGRAM YANG BENAR:
1. harga = 50000
2. jumlah = 3
3. total = harga * jumlah
4. Tampilkan total

Output: 150000 ✅
```

---

### 🔴 Tipe 2: Kesalahan Logika (Logic Error)

Program **berjalan tanpa error**, tapi hasilnya **salah** karena logikanya keliru.

Ini yang paling berbahaya — komputer tidak tahu ada yang salah karena instruksinya valid!

**Contoh:**
```
PROGRAM YANG SALAH (menghitung luas segitiga):
alas = 10
tinggi = 6
luas = alas * tinggi        ← Salah! Rumus segitiga adalah ½ × a × t

Output: 60 (bukan 30!)
```

```
PROGRAM YANG BENAR:
alas = 10
tinggi = 6
luas = (alas * tinggi) / 2  ← Benar!

Output: 30 ✅
```

---

### 🔴 Tipe 3: Kesalahan Penulisan (Syntax Error)

Kesalahan dalam **cara penulisan** kode — mirip typo atau salah tanda baca.

Contoh: lupa tanda kutip, nama variabel berbeda, tanda kurung tidak lengkap.

```
SALAH:
Tampilkan nama siswa      ← harusnya "nama_siswa" (ada underscore)
Tampilkan "Halo           ← lupa tanda kutip penutup

BENAR:
Tampilkan nama_siswa
Tampilkan "Halo"
```

[gambar tabel perbandingan tiga jenis bug dengan ikon berwarna: merah untuk syntax (kode tidak jalan), oranye untuk logic (kode jalan tapi salah), kuning untuk sequence (urutan salah)]

---

## 5.4 Cara Dasar Debugging 🔦

### Langkah 1: Baca Error Message

Kalau ada pesan error, **baca dengan teliti!** Biasanya ada petunjuk tentang:
- Di baris mana errornya
- Apa jenis errornya

### Langkah 2: Trace Program (Telusuri Manual)

Ikuti program **dari baris pertama**, bayangkan kamu adalah komputer, dan catat nilai setiap variabel.

**Contoh Tracing:**
```
skor = 0          ← skor: 0
skor = skor + 5   ← skor: 5
skor = skor + 5   ← skor: 10
skor = skor - 3   ← skor: 7
Tampilkan skor    ← Output: 7
```

Dengan tracing, kamu bisa melihat **di mana nilai mulai salah**.

### Langkah 3: Print/Tampilkan Nilai Variabel

Tambahkan perintah "Tampilkan" di berbagai titik program untuk melihat nilai variabel saat itu.

```
nilai_awal = 100
Tampilkan "Nilai awal: " + nilai_awal    ← Cek di sini

nilai_awal = nilai_awal * 0.5
Tampilkan "Setelah diskon: " + nilai_awal ← Cek di sini

total = nilai_awal + 20000
Tampilkan "Total akhir: " + total         ← Cek di sini
```

### Langkah 4: Isolasi Masalah

Kalau program panjang dan error, **potong kecil-kecil** dan test bagian per bagian. Temukan bagian mana yang bermasalah.

### Langkah 5: Cek Kondisi di Percabangan

Kalau bug ada di IF–ELSE, cek apakah kondisinya sudah tepat:

```
SALAH:
JIKA nilai > 75 MAKA:    ← Nilai 75 tidak masuk hitungan lulus!
    Tampilkan "Lulus"

BENAR:
JIKA nilai >= 75 MAKA:   ← >= berarti 75 ke atas, termasuk 75
    Tampilkan "Lulus"
```

---

## 5.5 Sikap Seorang Debugger yang Baik 🧘

1. **Tenang** — Panik tidak membantu. Semua programmer punya bug.
2. **Sistematis** — Jangan acak-acak kode tanpa rencana.
3. **Teliti** — Satu karakter yang salah bisa merusak segalanya.
4. **Dokumentasi** — Catat apa yang sudah dicoba dan hasilnya.
5. **Minta bantuan** — Tidak ada yang salah minta pendapat orang lain!

---

## 🎯 Rangkuman Bab 5

| Konsep | Penjelasan |
|--------|------------|
| Bug | Kesalahan dalam program |
| Debugging | Proses menemukan dan memperbaiki bug |
| Sequence Error | Urutan instruksi yang salah |
| Logic Error | Logika/rumus yang salah (program jalan tapi hasil salah) |
| Syntax Error | Kesalahan penulisan kode |
| Tracing | Menelusuri program baris per baris untuk menemukan bug |

---

## 🏋️ Latihan Bab 5

**Latihan 1 — Identifikasi Jenis Bug**  
Tentukan jenis bug (Sequence/Logic/Syntax) dari setiap program berikut:

```
Program A:
luas_lingkaran = jari_jari * jari_jari
jari_jari = 7
Tampilkan luas_lingkaran

Program B:
panjang = 10
lebar = 5
keliling = panjang + lebar        ← Rumus keliling persegi panjang?
Tampilkan keliling

Program C:
nama = Budi
Tampilkan nama
```

**Latihan 2 — Debug Program Ini**  
Temukan dan perbaiki semua bug:

```
nilai1 = 80
nilai2 = 90
nilai3 = 70

Tampilkan rata-rata
rata-rata = nilai1 + nilai2 + nilai3 / 3
```

*(Ada 2 bug! Bisa menemukannya?)*

**Latihan 3 — Trace Program**  
Ikuti program ini dan tuliskan nilai variabel di setiap langkah:

```
x = 5
y = 10
z = x + y
x = z - y
y = x * 2
z = y + x
Tampilkan x, y, z
```

---
---

# 🏆 PENUTUP & RANGKUMAN AKHIR

## Perjalanan Belajarmu

```
✅ BAB 1 — Kamu tahu apa itu coding dan cara berpikir computational
✅ BAB 2 — Kamu paham sequence dan loop (perulangan)
✅ BAB 3 — Kamu mengerti percabangan dan logika if-else
✅ BAB 4 — Kamu memahami variabel sebagai penyimpan data
✅ BAB 5 — Kamu bisa mengidentifikasi dan memperbaiki bug
```

## Konsep Besar yang Sudah Kamu Kuasai

| Konsep | Kata Kunci |
|--------|------------|
| Computational Thinking | Dekomposisi, Pola, Abstraksi, Algoritma |
| Sequence | Urutan, satu per satu, atas ke bawah |
| Loop | Pengulangan, counted, conditional, infinite |
| Conditional | IF, IF-ELSE, percabangan, kondisi |
| Variabel | Kotak data, nilai berubah, tipe data |
| Debugging | Bug, tracing, identifikasi, perbaikan |

---

## 🚀 Langkah Selanjutnya

Kamu sudah punya **fondasi yang kuat**!  
Dengan pemahaman ini, kamu siap untuk:

- **Scratch** — platform coding visual yang menyenangkan
- **Python** — bahasa programming terpopuler untuk pemula
- **Web Development** — membuat website dengan HTML, CSS, JavaScript
- **App Development** — membuat aplikasi mobile

> **"The best time to start coding was yesterday. The second best time is now."**
> 
> — Setiap programmer yang pernah ada

---

## 📚 Kamus Istilah Coding

| Istilah | Arti |
|---------|------|
| **Algoritma** | Langkah-langkah berurutan untuk menyelesaikan masalah |
| **Bug** | Kesalahan dalam program |
| **Coding/Programming** | Memberikan instruksi kepada komputer |
| **Computational Thinking** | Cara berpikir untuk menyelesaikan masalah secara sistematis |
| **Conditional** | Percabangan berdasarkan kondisi |
| **Debugging** | Proses mencari dan memperbaiki bug |
| **Dekomposisi** | Memecah masalah besar jadi bagian kecil |
| **If-Else** | Struktur percabangan jika-maka-kalau tidak |
| **Loop/Perulangan** | Menjalankan instruksi yang sama berkali-kali |
| **Pseudocode** | Penulisan algoritma dalam bahasa setengah-formal |
| **Sequence** | Urutan instruksi dari atas ke bawah |
| **Sintaks** | Aturan penulisan dalam bahasa pemrograman |
| **Variabel** | Tempat penyimpanan data dalam program |

---

*Modul Fundamental Coding — Untuk Pelajar SMP*  
*Selamat belajar dan selamat menjadi programmer masa depan! 🎉*