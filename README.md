# Instalasi dan Konfigurasi: Apache CloudStack

> **Kelompok 6** — Dokumentasi Proyek Cloud Computing

Anggota Kelompok:
- Muhammad Bryan Farras (2306230975)
- Muhammad Raditya Alif Nugroho (2306212745)
- Mutia Casella (2306202870)
- Muhammad Hilmy Mahardika (2306267006)
- Musyaffa Iman Supriadi (2306208464)
- Muhammad Pavel (2306242363)
- Dhafin Hamizan Setiawan (2306267145)
- Grace Yunike (2306267031)

---

## Daftar Isi

- [Step 1: SSH Berhasil & Tampilan Awal Ubuntu Server](#step-1-ssh-berhasil--tampilan-awal-ubuntu-server)
- [Step 2: Konfigurasi Jaringan Ubuntu Server VM & IP VM Ubuntu Server](#step-2-konfigurasi-jaringan-ubuntu-server-vm--ip-vm-ubuntu-server)
- [Step 3: Pengujian Konektivitas & Login Root](#step-3-pengujian-konektivitas--login-root)
- [Step 4: Instalasi Utility Sistem, Manajemen Password, dan Hak Akses SSH Root](#step-4-instalasi-utility-sistem-manajemen-password-dan-hak-akses-ssh-root)
- [Step 5: Konfigurasi Repository CloudStack & GPG Key](#step-5-konfigurasi-repository-cloudstack--gpg-key)
- [Step 6: Instalasi CloudStack Management & Setup Database MySQL](#step-6-instalasi-cloudstack-management--setup-database-mysql)
- [Step 10: Instalasi KVM, CloudStack Agent & Konfigurasi Hypervisor](#step-10-instalasi-kvm-cloudstack-agent--konfigurasi-hypervisor)
- [Step 11: CloudStack Management Service, Connected, & Membuat Zone Baru](#step-11-cloudstack-management-service-connected--membuat-zone-baru)

---

## Step 1: SSH Berhasil & Tampilan Awal Ubuntu Server

### Tujuan

Melakukan koneksi awal ke Ubuntu Server menggunakan protokol SSH untuk memastikan virtual machine dapat diakses dan siap digunakan sebagai server CloudStack.

### Proses yang Dilakukan

- Melakukan login ke Ubuntu Server menggunakan SSH
- Memverifikasi bahwa autentikasi pengguna berhasil dilakukan
- Memastikan sistem operasi Ubuntu Server berjalan normal
- Mengakses lingkungan Command Line Interface (CLI) sebagai media utama administrasi server
- Memeriksa informasi dasar sistem seperti penggunaan resource, alamat IP, dan status jaringan

![image](https://hackmd.io/_uploads/SJ1E2r0xMl.png)
![image](https://hackmd.io/_uploads/SJEE2BAxze.png)

### Kesimpulan

Tahap pertama berhasil dilakukan dengan ditandai oleh keberhasilan koneksi SSH ke Ubuntu Server. Sistem operasi berjalan normal, informasi jaringan berhasil diverifikasi, dan lingkungan server telah siap untuk melanjutkan proses konfigurasi jaringan serta instalasi komponen Apache CloudStack.

---

## Step 2: Konfigurasi Jaringan Ubuntu Server VM & IP VM Ubuntu Server

### Konfigurasi yang Dilakukan

- Mengubah file konfigurasi Netplan
- Menentukan alamat IP statis
- Mengatur interface jaringan utama
- Menyiapkan konfigurasi bridge untuk CloudStack

### Mengapa IP Statis Dibutuhkan?

CloudStack membutuhkan alamat IP yang tetap agar:

- Management Server dapat berkomunikasi dengan Compute Host
- Database dapat diakses secara konsisten
- API CloudStack tetap dapat dijangkau
- Routing traffic VM berjalan dengan benar

![image](https://hackmd.io/_uploads/rk6i6SAlzx.png)
![image](https://hackmd.io/_uploads/BJMa6BAxzg.png)
![image](https://hackmd.io/_uploads/r1A6aBCefg.png)

### Hasil

- Server memiliki alamat IP permanen
- Komunikasi antar komponen cloud menjadi stabil
- Infrastruktur siap untuk proses instalasi berikutnya

### Kesimpulan

IP statis menjadi fondasi komunikasi seluruh komponen CloudStack sehingga perubahan IP dapat dihindari.

---

## Step 3: Pengujian Konektivitas & Login Root

### Pengujian yang Dilakukan

**Test Koneksi Internet** untuk memastikan:
- Koneksi internet tersedia
- DNS berjalan dengan baik
- Routing jaringan telah benar

**Eskalasi Hak Akses** menggunakan `sudo -i` untuk masuk sebagai root.

### Mengapa Root Dibutuhkan?

Sebagian besar proses instalasi CloudStack memerlukan akses penuh untuk:

- Instalasi paket sistem
- Konfigurasi jaringan
- Modifikasi file konfigurasi
- Menjalankan service CloudStack

![image](https://hackmd.io/_uploads/Hk0ZAr0gMg.png)
![image](https://hackmd.io/_uploads/HkTf0rClMx.png)
![image](https://hackmd.io/_uploads/SkLmAS0xGg.png)
![image](https://hackmd.io/_uploads/BkAQCHCxGl.png)

### Hasil

- Koneksi internet berhasil
- DNS berfungsi normal
- Hak akses root berhasil diperoleh
- Server siap untuk instalasi CloudStack

### Kesimpulan

Tahap ini memastikan server memiliki konektivitas eksternal yang diperlukan untuk mengunduh paket CloudStack dan melakukan sinkronisasi layanan sistem.

---

## Step 4: Instalasi Utility Sistem, Manajemen Password, dan Hak Akses SSH Root

### Konfigurasi yang Dilakukan

- Install utilitas sistem: `openntpd`, `openssh-server`, `sudo`, `vim`, `tar`
- Aktifkan sinkronisasi waktu
- Install `intel-microcode` untuk stabilitas prosesor Intel
- Buat password root baru
- Modifikasi agar Root bisa login SSH
- Restart dan cek status layanan SSH

### Mengapa Dibutuhkan?

- **NTP**: Menjaga akurasi waktu server agar tidak terjadi error handshake antara CloudStack dan MySQL
- **intel-microcode**: Memastikan CPU fisik stabil saat menjalankan virtualisasi KVM
- **SSH Root**: Syarat wajib agar CloudStack Management Server bisa meremote dan mengontrol KVM Hypervisor secara otomatis

![image](https://hackmd.io/_uploads/Hk0r2SRlzg.png)
![image](https://hackmd.io/_uploads/SJo8hHRxGl.png)
![image](https://hackmd.io/_uploads/rkvPhSAezx.png)
![image](https://hackmd.io/_uploads/BJx_2S0xfx.png)
![image](https://hackmd.io/_uploads/B1QtnrCgMx.png)
![image](https://hackmd.io/_uploads/Skfh3H0eGx.png)

### Kesimpulan

Tahap ini berhasil melakukan sinkronisasi waktu server, optimasi CPU, dan mengaktifkan SSH Root Login. Langkah ini krusial agar CloudStack Management Server dapat melakukan otomatisasi penuh terhadap server via SSH.

---

## Step 5: Konfigurasi Repository CloudStack & GPG Key

### Konfigurasi yang Dilakukan

- Membuat folder baru untuk menyimpan kunci digital
- Mengunduh dan memasukkan GPG Key resmi Apache CloudStack
- Mendaftarkan URL repositori CloudStack ke dalam file pustaka lokal baru di `/etc/apt/sources.list.d/cloudstack.list`
- Mengecek hasil input repositori

### Mengapa Repositori & GPG Key Dibutuhkan?

- **Repository**: Paket instalasi CloudStack tidak ada di server bawaan Ubuntu, jadi harus ditambahkan jalur unduhan baru yang mengarah ke server resmi pengembangnya
- **GPG Key Authentication**: Berfungsi sebagai tanda tangan digital untuk memastikan paket aplikasi yang diunduh nanti asli, aman, dan belum dimodifikasi oleh pihak ketiga

![image](https://hackmd.io/_uploads/r1w03H0efe.png)
![image](https://hackmd.io/_uploads/r1QJaS0gMx.png)

### Kesimpulan

Tahap ini berhasil menambahkan jalur repositori baru dan otentikasi GPG Key. Langkah ini wajib dilakukan agar Ubuntu Server bisa mengenali dan mengunduh paket utama Apache CloudStack pada tahap berikutnya.

---

## Step 6: Instalasi CloudStack Management & Setup Database MySQL

### Konfigurasi yang Dilakukan

- Memastikan instalasi paket `cloudstack-management` dan `mysql-server` pada sistem
- Melakukan konfigurasi database user privileges khusus untuk sistem CloudStack
- Melakukan deploy dan import seluruh skema tabel relasional serta system templates ke dalam MySQL

### Mengapa Dibutuhkan?

- **CloudStack Management**: Berfungsi sebagai core component (otak cloud) untuk mengelola Web UI Dashboard, memproses API request, serta manajemen VM, network, dan storage
- **Setup Database**: CloudStack membutuhkan database relasional MySQL untuk menyimpan seluruh data operasional cloud, seperti data akun user, status VM, dan konfigurasi IP pool

![image](https://hackmd.io/_uploads/BkMWarCgfe.png)
![image](https://hackmd.io/_uploads/ryhWpS0gGl.png)
![image](https://hackmd.io/_uploads/rkIzpSAgfe.png)
![image](https://hackmd.io/_uploads/rkTXTrRgMe.png)
![image](https://hackmd.io/_uploads/rk3NpSCgzx.png)

### Kesimpulan

Tahap ini berhasil mengintegrasikan CloudStack Management Server dengan MySQL database. Sistem sudah siap menyimpan seluruh data konfigurasi operasional dari arsitektur private cloud yang akan dibangun.

---
---

## Step 7: Configure MySQL & MySQL Active

### Konfigurasi yang Dilakukan

- Memodifikasi file konfigurasi database MySQL pada path `/etc/mysql/mysql.conf.d/mysqld.cnf`.
- Menyesuaikan parameter krusial mesin database seperti menetapkan `server-id = 1`, mengatur batas `max_connections = 1000`, memperpanjang batas waktu tunggu `innodb_lock_wait_timeout = 600`, serta mengaktifkan binary logging dengan format `ROW`.
- Melakukan restart pada service database dan memverifikasi status keaktifan daemon MySQL pada port 3306 melalui perintah `systemctl status mysql`.

### Mengapa Dibutuhkan?

- **Optimalisasi Kinerja Database**: Penyesuaian ini diperlukan agar database mampu menangani beban koneksi paralel yang intensif dari komponen API, CloudStack Agent, dan Web UI secara bersamaan.
- **Pencegahan Deadlock & Konsistensi**: Pengaturan *lock wait timeout* yang tinggi mencegah terjadinya kegagalan (*deadlock*) saat pengalokasian resource cloud yang kompleks, sedangkan format log `ROW` menjaga konsistensi transaksi data.

![image](https://i.imgur.com/xFvvMww.png)
![image](https://i.imgur.com/fKunqiv.png)

### Kesimpulan

Tahap ini berhasil mengoptimalkan dan mengaktifkan service database MySQL sesuai dengan spesifikasi kebutuhan Apache CloudStack. Sistem database kini siap menerima koneksi operasional dan menangani transaksi data dari management server.

---

## Step 8: Deploy Database CloudStack

### Konfigurasi yang Dilakukan

- Menjalankan skrip utilitas bawaan `cloudstack-setup-databases` untuk menginisialisasi skema basis data secara otomatis.
- Membuat database relasional baru bernama `cloud` serta menyusun seluruh struktur tabel inti seperti tabel `domains`, `accounts`, `users`, `network_offerings`, dan `vm_instance`.
- Mengonfigurasi kunci enkripsi (*encryption key*) untuk mengamankan data sensitif cloud dan menyimpan parameter kredensial koneksi tersebut ke dalam file `/etc/cloudstack/management/db.properties`.

### Mengapa Dibutuhkan?

- **Penyediaan Basis Data Cloud**: CloudStack membutuhkan database relasional untuk menyimpan seluruh metadata, akun, dan data operasional cloud.
- **Validasi Jalur Data**: Proses inisialisasi ini berfungsi memvalidasi kredensial MySQL, memeriksa kompatibilitas versi database, dan memastikan Management Server memiliki jalur data yang terstruktur sebelum service utama dijalankan.

![image](https://i.imgur.com/F36b7Rf.png)

### Kesimpulan

Tahap ini berhasil mengintegrasikan CloudStack Management Server dengan MySQL database. Sistem sudah siap menyimpan seluruh data konfigurasi operasional dari arsitektur private cloud yang akan dibangun.

---

## Step 9: Setup NFS Primary & Secondary Storage

### Konfigurasi yang Dilakukan

- Menginstal paket pendukung shared storage `nfs-kernel-server` dan `quota` ke dalam sistem server.
- Membuat direktori penyimpanan fisik khusus pada path `/export/primary` dan `/export/secondary`.
- Mendaftarkan direktori tersebut ke dalam konfigurasi `/etc/exports` dengan memberikan opsi akses `rw, async, no_root_squash, no_subtree_check`.
- Menyesuaikan konfigurasi port spesifik untuk layanan pendukung NFS (seperti RPCMOUNTD, STATD, dan RQUOTAD) serta memastikan service aktif menggunakan perintah `systemctl status nfs-kernel-server`.

### Mengapa Dibutuhkan?

- **Shared Storage Terpusat**: CloudStack memerlukan penyimpanan bersama untuk memisahkan data compute dan data environment cloud.
- **Primary vs Secondary Storage**: **Primary Storage** digunakan khusus untuk menyimpan disk image dari VM yang sedang aktif berjalan (*running instances*), sedangkan **Secondary Storage** bertindak sebagai repositori tempat menyimpan aset statis seperti template OS, file ISO bootable, snapshot, dan volume backup.
- **Hak Akses Penuh**: Opsi `no_root_squash` wajib diberikan agar CloudStack System VM memiliki privilese penuh dalam mengelola file tanpa hambatan permission jaringan.

![image](https://i.imgur.com/X9NNM6r.png)
![image](https://i.imgur.com/Ecqm7Ts.png)
![image](https://i.imgur.com/gph9LxF.png)

### Kesimpulan

Tahap ini berhasil menyediakan dan mengonfigurasi shared storage terpusat berbasis NFS. Sistem penyimpanan kini siap dialokasikan untuk menampung disk instance aktif maupun penyimpanan aset template dan backup OS.

---

## Step 10: Instalasi KVM, CloudStack Agent & Konfigurasi Hypervisor

### Konfigurasi yang Dilakukan

- Instalasi paket `qemu-kvm` dan `cloudstack-agent` menggunakan apt-get
- Memodifikasi file `/etc/libvirt/qemu.conf` untuk mengaktifkan `vnc_listen` agar konsol VM bisa diakses
- Mengedit `/etc/libvirt/libvirtd.conf` untuk mengizinkan koneksi TCP tanpa TLS (`listen_tcp=1`, `auth_tcp="none"`) demi kemudahan komunikasi di lingkungan
- Merestart service dan memverifikasi status `cloudstack-agent`

### Mengapa Langkah ini Krusial?

- **KVM (Kernel-based Virtual Machine)**: Mengubah server Ubuntu fisik menjadi hypervisor yang mampu menjalankan Virtual Machine
- **CloudStack Agent**: Bertindak sebagai penghubung yang melaporkan kapasitas resource (CPU, RAM, Storage) ke Management Server
- **Konfigurasi TCP pada Libvirt**: Memungkinkan Management Server mengontrol host secara langsung tanpa hambatan autentikasi

![image](https://hackmd.io/_uploads/H1-vRBAezx.png)
![image](https://hackmd.io/_uploads/By9vCSAezx.png)
![image](https://hackmd.io/_uploads/ByauRSRlzl.png)

### Hasil

- Hypervisor KVM terinstal dan siap mengvirtualisasi resource
- Service `cloudstack-agent` berjalan dengan status `active (running)`
- Node Compute siap didaftarkan ke dalam Cluster dan menerima instruksi pembuatan VM

### Kesimpulan

Tahap ini mengaktifkan fungsi komputasi pada server. Keberhasilan aktivasi CloudStack Agent menandakan bahwa infrastruktur siap menerima beban kerja dan siap untuk tahap provisioning virtual machine selanjutnya.

---

## Step 11: CloudStack Management Service, Connected, & Membuat Zone Baru

### Konfigurasi yang Dilakukan

- Menjalankan `sudo systemctl start cloudstack-management` untuk mengaktifkan service inti
- Memverifikasi status service melalui `systemctl status` dan memastikan log inisialisasi database berjalan normal
- Mengakses antarmuka web melalui `http://<IP>:8080/client` dan login sebagai admin
- Menjalankan wizard **"Add Zone"** untuk mendefinisikan boundary infrastruktur: Zona jaringan, Pod, Cluster, Host, serta Primary & Secondary Storage

### Mengapa Langkah ini Krusial?

- **Management Server** adalah "otak" CloudStack yang mengelola REST API, job executor, usage metering, dan orkestrasi resource
- Status **"CONNECTED"** pada dashboard mengonfirmasi bahwa Management Server, Database, dan KVM Agent telah tersinkronisasi dengan baik
- Pembuatan **Zone** adalah fondasi multitenancy dan isolasi jaringan sebelum Virtual Machine dapat diprovisioning

![image](https://hackmd.io/_uploads/SyP6CBCxGg.png)
![image](https://hackmd.io/_uploads/rkb00rAlfx.png)
![image](https://hackmd.io/_uploads/r1o0CBRezl.png)

### Hasil

- Service berjalan stabil dengan status `active (running)` dan log upgrade database selesai
- Dashboard Apache CloudStack berhasil dimuat dan menampilkan status host **"CONNECTED"**
- Zone pertama (Zone1) berhasil terdaftar dalam sistem dan siap dikonfigurasi lebih lanjut

### Kesimpulan

Tahap ini menandai transisi dari fase instalasi infrastruktur ke fase operasional cloud. Dengan Management Server yang aktif dan Zone yang terdefinisi, sistem siap menerima konfigurasi network offering, template OS, dan provisioning Virtual Machine secara terprogram melalui UI atau API.

---

*Dokumentasi ini dibuat oleh Kelompok 6 sebagai bagian dari proyek Cloud Computing.*