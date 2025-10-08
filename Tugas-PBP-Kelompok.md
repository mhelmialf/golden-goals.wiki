<div align="center">

# 🏊‍♂️🚴‍♂️🏃‍♂️ **TRIACTIVE**  
### _Integrated Triathlon Lifestyle Platform_

</div>

---

## 👥 **Anggota Kelompok**
| Nama | NPM |
|------|------|
| Syakirah Zahra Dhawini | 2406353950 |
| Muhammad Helmi Alfarissi | 2406402416 |
| Randuichi Touya | 2406350021 |
| Justin Dwitama Seniang | 2406406742 |
| Jarred Muhammad Raditya | 2406432425 |
| Muhammad Kaila Aidam Riyan | 2406404781 |

---

## 🧭 **Deskripsi Aplikasi**

Di tengah meningkatnya tren gaya hidup sehat dan popularitas olahraga ketahanan (endurance sports) seperti lari, sepeda, dan renang di Indonesia, muncul sebuah tantangan besar: **fragmentasi ekosistem digital.**

Data menunjukkan bahwa para pegiat olahraga ini seringkali harus berpindah-pindah platform untuk memenuhi kebutuhan mereka:

> Perjalanan digital seorang atlet saat ini sangat terpecah-belah. Mereka memulai dengan aplikasi pelacak seperti Strava untuk mencatat setiap detail jarak dan durasi latihan. Untuk kebutuhan sosial, seperti berdiskusi dan mencari teman berlatih, mereka beralih ke media sosial layaknya Facebook. Saat membutuhkan peralatan baru, mereka harus membuka aplikasi e-commerce seperti Tokopedia atau Shopee. Bahkan untuk hal mendasar seperti memesan kolam renang atau stadion, mereka masih sering dihadapkan pada sistem pemesanan manual, membuktikan betapa tersebarnya semua kebutuhan mereka di berbagai platform yang berbeda.

Fragmentasi ini menciptakan **inefisiensi** dan **memecah belah pengalaman pengguna.**  
Seorang atlet harus mengelola banyak akun, komunitasnya tersebar, dan sulit menemukan semua yang dibutuhkan dalam satu tempat.

**Triathlon** (Triactive) lahir sebagai solusi dari masalah ini.  
Aplikasi kami adalah **sebuah platform terintegrasi** yang dirancang khusus untuk komunitas olahraga ketahanan di Indonesia. Kami menyiapkan semua kebutuhan atlet dan para peminat olahraga — mulai dari **pelacakan aktivitas, interaksi komunitas, jual-beli perlengkapan, hingga pemesanan fasilitas** — ke dalam **satu ekosistem yang solid dan mudah diakses.**

---

## 🌱 **Kebermanfaatan (Value Proposition)**

Triathlon memberikan nilai lebih bagi setiap aktor dalam ekosistem olahraga:

### 👤 Bagi Atlet (User)
Menyediakan **one-stop solution** yang menyederhanakan perjalanan olahraga mereka.  
Dari mencatat kemajuan pribadi, berdiskusi dengan sesama pegiat, membeli perlengkapan, hingga memesan tempat latihan — semua dapat dilakukan tanpa meninggalkan aplikasi.

### 💼 Bagi Penjual (Seller)
Menawarkan **akses langsung ke pasar yang sangat tertarget.**  
Penjual dapat dengan mudah menjangkau komunitas atlet yang relevan dan membutuhkan produk mereka.

### 🏟️ Bagi Pengelola Fasilitas (Facility Administrator)
Membuka **kanal pemasaran baru** dan menyederhanakan proses manajemen pemesanan, meningkatkan visibilitas dan okupansi fasilitas.

Dengan menyatukan komunitas dan layanan, **Triathlon tidak hanya menjadi sebuah aplikasi**, tetapi **sebuah pusat digital yang mendukung pertumbuhan gaya hidup aktif di Indonesia.**

---

## 🧩 **Daftar Modul yang Akan Diimplementasikan**

### 1. 👤 User Profile — _Helmi_
Modul **User Profile** memungkinkan pengguna memiliki beberapa peran (_User, Seller, Facility Administrator_) dan melakukan **switch role** pada halaman profil.  
Tampilan data akan menyesuaikan role aktif:

- **User:** menampilkan aktivitas olahraga (Activities), forum post, dan review di Place Recommendation.  
- **Seller:** menampilkan daftar produk yang dijual (Shop).  
- **Facility Administrator:** menampilkan daftar fasilitas yang dikelola, opsi tambah fasilitas, serta daftar tiket pemesanan (Ticket).

Implementasi mengikuti pola **MVT Django**:
- **Model:** menyimpan data user profile, role, dan relasi dengan modul lain.  
- **View:** menentukan tampilan data sesuai role aktif dan menyediakan endpoint untuk switch role.  
- **Template:** menggunakan tampilan berbeda untuk setiap role, baik untuk tampilan diri sendiri maupun saat profil dilihat orang lain.

---

### 2. 💬 Forum — _Aidam_
Modul **Forum** memungkinkan user membuat, membaca, dan berinteraksi melalui **threads dan replies**, sistem diskusi terinspirasi Hypixel Forums.  
Fitur utama:
- Sistem **bumping otomatis** ketika ada balasan baru pada sebuah thread.
- Pengguna dapat memfilter thread berdasarkan kategori, popularitas, dan filter lainnya.

Fungsionalitas per peran:
- **User:** membuat, membalas, mengedit, menghapus, upvote/downvote.  
- **Admin:** moderasi, hapus thread, kunci diskusi, pinned thread.

**Implementasi MVT Django:**
- **Model:** menyimpan thread, reply, category, dan upvote/downvote.  
- **View:** menampilkan daftar thread, mengelola logika posting dan filtering.  
- **Template:** tampilan utama forum, detail thread, formulir post, tombol interaksi, dan filter dropdown.

---

### 3. 🛒 Shop — _Jarred_
Modul **Shop** memungkinkan pengguna berperan sebagai:
- **User:** melihat katalog, menambah ke keranjang/wishlist, membeli.  
- **Seller:** menambah, mengedit, dan menghapus produk.  
- **Admin:** menghapus produk dari semua user.

**Implementasi MVT Django:**
- **Model:** menyimpan nama, harga, stok, kategori, thumbnail, deskripsi.  
- **View:** logika jual beli dan tampilan produk.  
- **Template:** interface CRUD dan pembelian produk.

---

### 4. 🏃 Activities — _Touya_
Modul **Activities** memungkinkan pengguna menyimpan dan meninjau data kegiatan olahraga mereka.  
Mirip halaman profil pribadi, pengguna dapat melihat histori latihan, menambah aktivitas baru, dan melihat statistik.

**Implementasi MVT Django:**
- **Model:** tempat, tipe olahraga, durasi, timestamp, jarak, notes, kalori.  
- **View:** menambahkan, melihat, menghapus, mengedit, dan memfilter aktivitas.  
- **Template:** tampilan CRUD dan statistik aktivitas.

---

### 5. 🎫 Ticket — _Syakirah_
Modul **Ticket** menyederhanakan proses pemesanan tiket fasilitas olahraga.  
Fitur:
- **User:** mencari fasilitas, memeriksa jadwal real-time, memesan tiket.  
- **Administrator:** memantau transaksi real-time, melihat detail pemesanan, melacak pendapatan.

**Implementasi MVT Django:**
- **Model:** menyimpan data pemesan, tempat, harga, dan waktu tiket.  
- **View:** logika pemesanan dan pengelolaan tiket.  
- **Template:** tampilan daftar pemesanan dan detail tiket.

---

### 6. 📍 Place — _Justin_
Modul **Place** memungkinkan pengguna melihat rekomendasi tempat latihan.

Fungsionalitas:
- **User:** mencari tempat, melihat detail, memesan, memberi rating dan ulasan.  
- **Facility Administrator:** mendaftarkan fasilitas, mengelola informasi, memantau data pemesanan.

**Implementasi MVT Django:**
- **Model:** data tempat (nama, lokasi, deskripsi).  
- **View:** logika daftar dan detail tempat.  
- **Template:** tampilan daftar dan detail.

---

## 🧑‍💻 **Role atau Peran Pengguna**

| Role | Deskripsi |
|------|------------|
| **User** | Membuat dan mengedit profil, berbagi informasi di Forum, memantau aktivitas di Activities, berbelanja di Shop, membeli tiket di Ticket, melihat rekomendasi tempat di Place. |
| **Admin** | Memantau seluruh aktivitas aplikasi, moderasi Forum, mengelola data Profile, memastikan Shop, Ticket, dan Place berjalan lancar. |
| **Seller** | Menjual perlengkapan olahraga melalui Shop, mengelola produk (tambah/edit/hapus), melihat pesanan. |
| **Facility Administrator** | Menyediakan tiket masuk fasilitas olahraga, mengelola profil tempat, melihat daftar pembeli tiket, dan mendaftarkan tempat ke Place Recommendation. |

---

## 🔗 **Tautan Penting**

📂 **Dataset:**  
[Google Drive Dataset](https://drive.google.com/drive/folders/1N8zSOGo4KKSOg_YYxX-ngqi-TUjhA1hB)

🌐 **Deployment (PWS):**  
[https://muhammad-kaila-triathlon.pbp.cs.ui.ac.id/](https://muhammad-kaila-triathlon.pbp.cs.ui.ac.id/)

🎨 **Figma Design:**  
[https://www.figma.com/design/jaqK9yFhlyMr03exmJUfVW/Design-Triathlon?node-id=0-1&t=RjX83ibJqvmN9suQ-1](https://www.figma.com/design/jaqK9yFhlyMr03exmJUfVW/Design-Triathlon?node-id=0-1&t=RjX83ibJqvmN9suQ-1)

---

<div align="center">

✨ _Built with passion for endurance athletes. Together, we make Indonesia more active._ 💪  
Made with ❤️ by **Team Triactive**

</div>
