## Cara Menampilkan File .exe di CMD Beserta Direktori-nya

**Memahami Perintah `dir`**

Untuk menampilkan daftar file beserta direktori di Command Prompt (CMD), perintah yang paling sering digunakan adalah **`dir`**. Perintah ini sangat fleksibel dan dapat disesuaikan dengan berbagai kebutuhan.

**Cara Dasar Menampilkan File .exe:**

1. **Buka Command Prompt:**
   * Tekan tombol Windows + R, ketik `cmd`, lalu tekan Enter.

2. **Navigasi ke Direktori:**
   * Gunakan perintah `cd` (change directory) untuk berpindah ke direktori yang ingin Anda periksa. Contoh:
     * `cd C:\Program Files` untuk berpindah ke folder Program Files di drive C.
     * `cd ..` untuk naik satu tingkat direktori.

3. **Jalankan Perintah `dir`:**
   * Ketik `dir *.exe` dan tekan Enter. Tanda bintang (*) berfungsi sebagai wildcard, artinya akan mencari semua file dengan ekstensi .exe.

**Contoh:**

Jika ingin melihat semua file .exe di direktori `C:\Windows\System32`, ketik:

```
cd C:\Windows\System32
dir *.exe
```

**Memperhalus Hasil Pencarian:**

* **Menampilkan Informasi Lebih Detail:**
  * `dir *.exe /s`: Menampilkan semua file .exe di direktori saat ini dan subdirektori-nya.
  * `dir *.exe /p`: Menampilkan hasil secara berhalaman, sehingga lebih mudah dibaca.
  * `dir *.exe /o:n`: Mengurutkan hasil berdasarkan nama file.
  * `dir *.exe /o:d`: Mengurutkan hasil berdasarkan tanggal modifikasi.
  * **Banyak opsi lain yang tersedia, Anda bisa mengetik `dir /?` untuk melihat daftar lengkapnya.**

* **Mencari File Spesifik:**
  * `dir *notepad*.exe`: Mencari file .exe yang namanya mengandung kata "notepad".
  * `dir /s "C:\Program Files\*" *.exe`: Mencari semua file .exe di dalam direktori "C:\Program Files" dan subdirektori-nya.

**Contoh Penggunaan Lanjutan:**

* **Menampilkan Ukuran File:**
  ```
  dir *.exe /s /o:s
  ```
  Perintah di atas akan menampilkan semua file .exe beserta ukurannya, diurutkan berdasarkan ukuran dari yang terbesar.

* **Mencari File yang Termodifikasi Setelah Tanggal Tertentu:**
  ```
  forfiles /p "C:\Program Files" /s /m *.exe /d +01012023 /c "cmd /c echo @file"
  ```
  Perintah ini akan mencari semua file .exe di direktori "C:\Program Files" dan subdirektori-nya yang dimodifikasi setelah tanggal 1 Januari 2023.

**Tips Tambahan:**

* **Gunakan Tab untuk Otomatis Melengkapi:** Ketik beberapa huruf pertama dari nama direktori atau file, lalu tekan tombol Tab untuk mencoba melengkapi secara otomatis.
* **Gunakan Panah Atas dan Bawah:** Untuk mengulang perintah sebelumnya, gunakan panah atas dan bawah pada keyboard.
* **Salin Hasil ke Clipboard:** Tekan tombol kanan mouse pada jendela CMD, pilih "Mark", lalu sorot teks yang ingin Anda salin, kemudian tekan Ctrl+C.

**Penting:**

* **Hati-hati Saat Menghapus File:** Jangan sembarangan menghapus file .exe, terutama jika Anda tidak yakin fungsinya. Menghapus file sistem yang penting dapat menyebabkan masalah pada komputer Anda.
* **Gunakan Command Prompt dengan Bijak:** Command Prompt adalah alat yang sangat powerful, tetapi juga bisa berbahaya jika digunakan dengan tidak benar. Selalu pastikan Anda memahami perintah yang akan Anda jalankan sebelum menjalankannya.

Dengan memahami dasar-dasar penggunaan perintah `dir`, Anda dapat dengan mudah mencari dan mengelola file .exe di komputer Anda.


***

***

***

***

***
**Jika Anda hanya ingin menampilkan nama file .exe tanpa informasi tambahan seperti ukuran atau tanggal modifikasi, Anda bisa menggunakan perintah `dir` dengan parameter `/b`:**

```bash
dir *.exe /b
```

**Parameter `/b`** akan menampilkan hasil dalam format dasar, yaitu hanya nama file tanpa informasi tambahan lainnya.

**Contoh:**

Misalnya, Anda ingin melihat daftar semua file .exe yang ada di dalam folder "C:\Program Files", Anda bisa mengetikkan perintah berikut:

```bash
cd C:\Program Files
dir *.exe /b
```

Perintah ini akan menampilkan daftar nama file .exe yang ada di folder "C:\Program Files" secara berurutan, satu nama file per baris.

**Untuk hasil yang lebih spesifik, Anda bisa menggabungkan dengan parameter lainnya:**

* **Mencari file di seluruh subdirektori:**
  ```bash
  dir *.exe /s /b
  ```
* **Mengurutkan berdasarkan nama file:**
  ```bash
  dir *.exe /on /b
  ```
* **Mengurutkan berdasarkan tanggal modifikasi:**
  ```bash
  dir *.exe /od /b
  ```

**Contoh lain:**

Jika Anda ingin mencari file .exe yang namanya mengandung kata "chrome" di dalam folder "C:\Program Files" dan subdirektori-nya, Anda bisa menggunakan:

```bash
dir C:\Program Files\*chrome*.exe /s /b
```

**Penting:**

* **Wildcard (*):** Tanda bintang (*) berfungsi sebagai wildcard, artinya akan mencocokkan dengan karakter apa pun.
* **Parameter:** Parameter adalah opsi tambahan yang diberikan setelah perintah untuk mengubah perilaku perintah tersebut.

Dengan menggunakan kombinasi parameter yang tepat, Anda dapat dengan mudah menyesuaikan tampilan hasil perintah `dir` sesuai dengan kebutuhan Anda.

**Apakah Anda ingin tahu lebih banyak tentang penggunaan perintah `dir` atau perintah CMD lainnya?**
