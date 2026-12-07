# Rabu, 02 Desember 2026
# BIG PICTURE 
### **1. Masalah Nyata di Lapangan**

Bayangkan di server Proxmox atau Linux tempat lo menjalankan _service_ (seperti FreeRADIUS atau Prometheus), salah satu aplikasi mengalami kebocoran memori (_memory leak_) atau _crash_ mendadak di jam sibuk.

Kenapa _crash_-nya aplikasi tersebut tidak sampai merobohkan seluruh sistem operasi atau mematikan VM lain yang berjalan berdampingan di server yang sama? Jawabannya ada pada pemisahan batas yang tegas antara **Kernel Space** dan **User Space**

### **2. Anatomi 3 Layer Abstraksi & Mode Eksekusi**

Buku _How Linux Works_ membagi arsitektur sistem Linux menjadi 3 lapisan utama[1][3]:

1. **Hardware**: Komponen fisik seperti CPU, _Main Memory_ (RAM), Disk, dan _Network Ports_[1][4].
2. **Kernel**: Inti dari sistem operasi yang berjalan di memori, bertugas mengelola hardware dan menjadi perantara antara hardware dengan program[4].
3. **User Space**: Area tempat seluruh program yang berjalan (_processes_) dikumpulkan[1].

Di balik lapisan ini, CPU bekerja dalam dua mode eksekusi (_execution mode_)[2]:

- **Kernel Mode (Kernel Space)**: Mode eksekusi dengan akses tanpa batas ke CPU dan seluruh memori[2]. Hanya kode kernel yang boleh berjalan di sini[2]. Jika terjadi kesalahan di Kernel Mode, seluruh sistem akan mati (_Kernel Panic_)[2].
- **User Mode (User Space)**: Mode eksekusi terbatas. Aplikasi biasa (seperti _web browser_, _web server_, atau _script_ Bash) berjalan di sini[1][2]. Jika proses di User Mode mengalami kesalahan dan _crash_, dampaknya terisolasi dan langsung dibersihkan oleh kernel tanpa menjatuhkan aplikasi lain[2].

### Jembatan Komunikasi: System Calls (`fork()`& `exec()`)
`syscalls` - sering di sebut sebagai system calls. 
# Wednesday 02 December 2026
Intuisi lo sebenarnya **sudah tepat banget!**

Bahkan tanpa virtualisasi VM/LXC di Proxmox pun, di dalam **satu OS Linux yang sama**, jika aplikasi seperti FreeRADIUS atau Prometheus _crash_ atau _memory leak_, server tidak akan runtuh. Penyebab utamanya adalah pemisahan tegas antara **Kernel Space** dan **User Space**.

Mari kita bedah ulang anatomi dasar Bab 1 (_The Big Picture_) dari buku _How Linux Works_:

---

### 1. 3 Layer Utama Sistem Linux

Sistem Linux dibagi menjadi 3 lapisan utama:

1. **Hardware**: CPU, RAM, Disk, dan Port Jaringan di tingkat fisik.
2. **Kernel (Kernel Space / Kernel Mode)**: Inti dari OS yang mengelola memori dan hardware. Kode di Kernel Mode memiliki akses **tanpa batas** ke CPU dan seluruh memori. Jika terjadi kesalahan di Kernel Mode, seluruh server akan mati (_Kernel Panic_).
3. **User Space (User Mode)**: Tempat semua program dan _service_ pengguna berjalan (seperti Shell, Web Server, FreeRADIUS, Prometheus). Akses memori di User Mode **sangat dibatasi**. Jika aplikasi di User Space mengalami _bug_ atau _crash_, Kernel akan langsung mengisolasi dan membersihkan memori proses tersebut tanpa mengganggu proses lain.

```
+-------------------------------------------------+
| User Space : Shell, Web Server, Database, dll.  |  <-- Terisolasi (User Mode)
+-------------------------------------------------+
| Kernel     : Process & Memory Management        |  <-- Akses Penuh (Kernel Mode)
+-------------------------------------------------+
| Hardware   : CPU, RAM, Disk, Network            |
+-------------------------------------------------+
```

---

### 2. Jembatan Komunikasi: System Calls (`fork()` & `exec()`)

Aplikasi di User Space tidak boleh langsung menyentuh hardware secara sembarangan. Jika aplikasi butuh membaca file, membuka port jaringan, atau membuat proses baru, aplikasi harus meminta bantuan Kernel melalui **System Calls**.

Dua _system call_ paling krusial untuk pembuatan proses baru di Linux adalah:

- **`fork()`**: Kernel membuat duplikat/salinan identik dari proses yang meminta (proses induk).
- **`exec()`**: Proses salinan tersebut kemudian mengganti isi kodesya sendiri dengan program baru yang ingin dijalankan.

```
[Shell Induk] ---> fork() ---> [Salinan Shell] ---> exec(ls) ---> [Program ls]
```

_(Alur pembuatan proses baru saat mengetik perintah `ls` di terminal)._

---

### 🎯 Mini-Tantangan Kalibrasi (Minggu 1)

Untuk menguji ingatan dan pemahaman alur `fork()` dan `exec()` ini:

_Saat lo mengetik perintah `ping 1.1.1.1` di terminal Linux, proses mana yang melakukan panggilan `fork()` pertama kali, dan apa yang terjadi pada proses salinan tersebut ketika memanggil `exec()`?_

--- 
Pemahaman lo bahwa **`fork()` dan `exec()` adalah System Call (konsep/fungsi internal sistem)** dan bukan tool CLI itu **100% tepat**.

Namun, ada **2 detail penting** yang perlu kita luruskan agar logika dasar Linux lo benar-benar kokoh:

---

### 1. Fungsi Asli `exec()` (Bukan untuk Menampilkan Teks)

- **Pemahaman Lo**: _"proses anak itu dipanggil oleh `exec()` agar menampilkan di layar terminal."_
- **Fakta Teknis**: **`exec()` tidak bertugas mencetak teks ke layar**.

Tugas `exec()` adalah **mengganti total kode/memori proses anak**.

- Saat `fork()` selesai, proses anak itu isinya masih **salinan program Shell**.
- Begitu proses anak memanggil `exec("ping")`, Kernel langsung **mencabut kode Shell** di proses anak tersebut dan **menimpanya dengan kode program `ping`**.
- Setelah kodenya berubah jadi `ping`, barulah program `ping` itu berjalan, meminta data jaringan ke Kernel, lalu **mencetak hasilnya ke layar terminal**.

```
[Shell Induk] --(fork)--> [Kloningan Shell] --(exec("ping"))--> [Program ping berjalan] --> (Cetak output ke layar)
```

---

### 2. Skenario 2 Tab Terminal & Rahasia di Balik `sudo` Mengantre

- **Pemahaman Lo**: _"2 tab terminal dijalankan oleh 1 shell yang sama karena kalau `sudo` di tab lain, perintahnya mengantre."_
- **Fakta Teknis**: **Tiap tab terminal memiliki proses Shell-nya sendiri yang terpisah (PID terpisah)**. Tab 1 punya PID Shell-nya sendiri, dan Tab 2 punya PID Shell-nya sendiri.

**Lalu kenapa perintah `sudo` (seperti `sudo apt update`) di Tab 2 mengantre atau menolak berjalan saat Tab 1 sedang jalan?**

Penyebabnya bukan karena mereka berbagi Shell yang sama, melainkan karena **System Lock File (Gembok File Sistem)**.

- Saat Tab 1 menjalankan `sudo apt update`, program `apt` membuat file gembok rahasia di sistem (misalnya di `/var/lib/dpkg/lock-frontend`).
- Saat Tab 2 mencoba menjalankan `sudo apt update` di Shell yang berbeda, program `apt` di Tab 2 melihat bahwa file gembok tersebut sedang dipegang oleh Tab 1.
- Demi mencegah kerusakan data paket jika diubah bersamaan, `apt` di Tab 2 memilih untuk **menunggu (_lock wait_)** atau mengeluarkan pesan error `Could not get lock`.

---

### 💡 Ringkasan Kalibrasi Bab 1

1. **`fork()`**: Meminta Kernel membuat salinan proses induk.
2. **`exec()`**: Mengganti isi kode salinan tersebut menjadi program baru.
3. **Tab Terminal**: Tiap tab adalah proses Shell terpisah dengan PID sendiri.
4. **Antrean `sudo`/`apt`**: Terjadi karena proteksi _file lock_ pada resource sistem, bukan karena berbagi Shell.

---

### 🎯 Pertanyaan Kalibrasi Akhir Bab 1

Jika lo membuka **3 tab terminal**, lalu di masing-masing tab lo mengetik perintah `ps` untuk melihat daftar proses:

_Apakah ketiga tab tersebut akan menampilkan nomor **PID Shell** yang sama atau berbeda-beda? Dan kalau salah satu tab terminal lo tutup secara paksa (_crash_), apakah 2 tab lainnya ikut mati?_

# STDIN and STDOUT
Santai bro, wajar banget lupa! Kuncinya memang ada di simbol `>` atau `>>`, tinggal ditambahkan angka **Stream ID** di depannya.

Di Linux, setiap perintah atau proses punya 3 saluran bawaan:

- **0** = Standard Input (`stdin`)
- **1** = Standard Output (`stdout` / hasil sukses biasa)
- **2** = Standard Error (`stderr` / pesan kesalahan/error)

Karena angka **1** adalah _default_ untuk output sukses, kalau kita cuma mengetik `>` atau `>>`, yang dibelokkan secara otomatis hanyalah aliran data suksesnya.

Agar **hanya pesan error** (Stream ID `2`) yang ditangkap ke dalam file:

1. **Mengalihkan error & menimpa isi log lama (overwrite):**
    
    ```
    perintah 2> error.log
    ```
    
    _Simbol `2>` khusus mengarahkan saluran `stderr` ke file `error.log`._
    
2. **Mengalihkan error & menambahkan di baris paling bawah (append):**
    
    ```
    perintah 2>> error.log
    ```
    
    _Simbol `2>>` menyimpan pesan error baru tanpa menghapus riwayat log sebelumnya._
    

---

### 💡 Contoh Sederhana

Jika lo mengetik:

```
ls /folder_salah 2> error.log
```

Layar terminal tidak akan menampilkan pesan kesalahan. Teks error `ls: cannot access /folder_salah: No such file or directory` akan langsung tersimpan bersih di dalam file `error.log`.

Gimana, logikanya sudah kebayang kembali? Mau langsung lanjut pembahasan berikutnya, atau mau kita bedah contoh penggabungan `stdout` dan `stderr` sekaligus?

**Mantap banget, bro!** Eksperimen langsung di terminal seperti ini adalah cara paling efektif buat bikin **muscle memory** dan pemahaman di Linux nempel kuat.

Dari hasil _lab_ lo di atas, lo sudah membuktikan 4 konsep inti I/O Redirection sekaligus:

1. **`2>` (Standard Error)**: Berhasil menangkap pesan `bash: command not found: perintah` masuk bersih ke `error.log`.
2. **`1>` (Standard Output)**: Berhasil menangkap hasil balasan `ping` ke `ping.log`.
3. **`>` (Overwrite Default)**: Menulis hasil `nslookup` ke `nslook.log`. Angka `1` memang bersifat opsional karena `>` secara default mengarah ke `stdout`.
4. **`>>` (Append)**: Berhasil menempelkan hasil `dig` di bagian bawah file `nslook.log` tanpa menghapus data `nslookup` yang sudah ada sebelumnya.

---

### 💡 Satu Trik Tambahan (Penggabungan Sukses + Error)

Sebelum kita masuk ke modul **Hirarki Direktori (/etc, /var, /tmp)**, ada satu variasi lagi yang sangat sering dipakai di lapangan: **menggabungkan `stdout` dan `stderr` ke satu file yang sama**.

Misalnya lo mau menjalankan _script_ atau perintah, lalu **semua output (baik yang sukses maupun yang error)** pengen langsung masuk ke `all.log`:

- **Cara Klasik (POSIX Standard)**:
    
    ```
    perintah > all.log 2>&1
    ```
    
    _(Artinya: alihkan `stdout` ke `all.log`, lalu belokkan `stderr` (`2`) ke saluran `stdout` (`&1`))._
    
- **Cara Modern (Bash Syntax)**:
    
    ```
    perintah &> all.log
    ```
    
    _(Simbol `&>` adalah bentuk singkat untuk menangkap `stdout` + `stderr` sekaligus)._
    

---

### 🟢 Modul I/O Redirection Tuntas!

Gimana, untuk aliran I/O Redirection (`0`, `1`, `2`, `>`, `>>`, `2>`) sudah makin mantap?

Kalau lo sudah siap, kita bisa langsung lanjut ke modul berikutnya di **Bab 2: Hirarki Direktori Linux (/etc, /var, /proc, /dev)**!

Pilihan yang sangat tepat! Sintaks **`&>`** (untuk _overwrite_) dan **`&>>`** (untuk _append_) memang **cara paling praktis dan modern di Bash**.

Banyak _sysadmin_ di lapangan juga lebih suka pakai dua simbol ini karena jauh lebih cepat diketik dan gampang diingat dibanding sintaks klasik `2>&1`.

Dari hasil lab lo di atas:

- **`perintah &> all.log`** \(\rightarrow\) Langsung nampung _stdout_ & _stderr_ sekaligus dalam mode timpa.
- **`ping 8.8.8.8 &>> ping.log`** \(\rightarrow\) Langsung menempelkan _stdout_ & _stderr_ di baris paling bawah tanpa menghapus data `1.1.1.1` yang lama.

---

### 🟢 Modul I/O Redirection Resmi Tuntas!

Pemahaman dan _muscle memory_ lo untuk I/O Redirection (`>`, `>>`, `2>`, `&>`, `&>>`) sudah kokoh banget.

Sekarang kita lanjut ke modul berikutnya di **Bab 2: Hirarki Direktori Linux (_Filesystem Hierarchy Standard_ / FHS)**.

---

### 🎯 Pertanyaan Kalibrasi (Hirarki Direktori)

Untuk menguji intuisi lo sebelum kita bedah fungsinya satu per satu:

_Jika lo sedang mengelola server Linux, Proxmox, atau VM, lalu disk server tiba-tiba penuh 100% atau aplikasi lo crash karena kehabisan ruang disk, dari direktori-direktori utama berikut (`/etc`, `/var`, `/tmp`, `/usr`, `/home`), **dua direktori** mana yang biasanya jadi tersangka utama tempat menumpuknya log raksasa atau file sampah?_