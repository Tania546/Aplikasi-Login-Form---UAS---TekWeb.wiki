# Membuat Front end (Angular)
### Pertama - tama kita membuat project terlebih dahulu dengan menggunakan cmd lalu tuliskan perintah **`ng new Login Form CRUD - Angular`** , selanjutnya pilihlah yang `CSS`. 
### Kemudian jika menggunakan Windows buka cmd masuk ke dalam project dengan perintah **`cd Login Form CRUD - Angular`**
### Membuat buku alamat dengan cara buka cmd kemudian tulis perintah ng g c buku-alamat dan membuat module buku-alamat
![image](https://user-images.githubusercontent.com/62320821/88678639-e1723500-d118-11ea-945f-85a16c9ec395.png)

### Selanjutnya jalankan perintah untuk memasang Material Design
      ng add @angular/material
### Kemudian buatlah file pada `material.ts` dan masukan kode berikut :

![image](https://user-images.githubusercontent.com/62320821/88674861-84748000-d114-11ea-917b-ecd9497c005d.png)
![image](https://user-images.githubusercontent.com/62320821/88674875-88080700-d114-11ea-87f0-c37faf62c2f3.png)

### Membuat Login 
dengan cara masuk ke dalam project kemudian ketikkan perintah `ng generate component Login` , maka hasilnya :
![image](https://user-images.githubusercontent.com/62320821/88675037-b71e7880-d114-11ea-888b-4e62bab43fa8.png)

### Mengatur routing
Buka `app.routing-module.ts` kemudian import LoginComponent dan TodoComponent, lalu tambahkan objek route di dalam routes sehingga menjadi seperti ini :

![image](https://user-images.githubusercontent.com/62320821/88676940-e2a26280-d116-11ea-83b4-92cb9c9fcf7d.png)

### Membuat Desain UI
Buka file `login.component.ts` , dan sesuaikan kode menjadi seperti berikut :
![image](https://user-images.githubusercontent.com/62320821/88676977-f0f07e80-d116-11ea-8e7f-5263a7abc72c.png)

Buka file `login.component.html`, dan sesuai kan kode seperti gambar di bawah ini :
![image](https://user-images.githubusercontent.com/62320821/88677027-ffd73100-d116-11ea-8bc1-d05545a4433c.png)

Hasil kode di atas, sebagai berikut :

![image](https://user-images.githubusercontent.com/62320821/88678017-32355e00-d118-11ea-8da1-556dd8c176d0.png)

Kemudian buka file `login.component.css` dengan kode css berikut :
![image](https://user-images.githubusercontent.com/62320821/88677179-285f2b00-d117-11ea-9c2d-42ec3efc28ae.png)

# Membuat Back end (CodeIgniter3)
Pertama – tama hidupkan `xampp` nya terlebih dahulu, lalu Unduh file dari `repositori github https://github.com/faridsurya/restapi_codeigniter3.` Kemudian ekstrak hasil yang sudah di download dan ganti namanya menjadi `rest-api`, selajutnya pindahkan `rest-api` ke dalam `htdocs` pada `xampp`

![image](https://user-images.githubusercontent.com/62320821/88679754-f56a6680-d119-11ea-9441-e89f2761a73e.png)

Pastikan isi folder `rest-api`, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62320821/88679800-03b88280-d11a-11ea-9f79-87fe9cf21b2d.png)

Berikutnya membuat api service, dengan menjalankan di `cmd` dengan perintah `ng g service api` maka akan menciptakan dua file, yaitu `api.service.ts` dan `api.service.spec.ts`

Kemudian buka file `api.service.ts`

![image](https://user-images.githubusercontent.com/62320821/88680090-51cd8600-d11a-11ea-9964-38ed5697b47f.png)

Tambahkan HttpClientModule, pada file `app.module.ts` , seperti seperti di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/88680157-60b43880-d11a-11ea-893f-09da71f98833.png)

Tambahkan kode pada file `app.component.ts`

![image](https://user-images.githubusercontent.com/62320821/88680201-70cc1800-d11a-11ea-8446-c401f6044915.png)

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian `Network` dan perhatikan gambar dibawah menunjukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

![image](https://user-images.githubusercontent.com/62320821/88680251-804b6100-d11a-11ea-80d3-0de5b7f3241a.png)

### Menampilkan data server
Buatlah Database terlebih dahulu

![image](https://user-images.githubusercontent.com/62320821/88680322-90634080-d11a-11ea-921f-3410a16621f4.png)

Buka file pada `application > config > database.php` dan isikan buku_alamat pada atribut database, sesuai kan dengan nama database yang kalian buat

![image](https://user-images.githubusercontent.com/62320821/88680377-a113b680-d11a-11ea-95ec-099c1859cfd3.png)

Selanjutnya buka file pada `application > controller > api.php` , seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/88680443-b4bf1d00-d11a-11ea-88d4-5b7b5b4b4948.png)

![image](https://user-images.githubusercontent.com/62320821/88680507-c56f9300-d11a-11ea-9649-0b7de46a73f9.png)

### Menambahkan data baru 
Buka Kembali file `api.service.ts` dan tambahkan kode menjadi seperti di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/88682119-84787e00-d11c-11ea-90ce-c26fda2ff730.png)

Buka file `tambah-alamat.component.ts`

![image](https://user-images.githubusercontent.com/62320821/88682170-92c69a00-d11c-11ea-800b-df985e97bfa7.png)

Kemudian buka file `tambah-alamat.component.html`

![image](https://user-images.githubusercontent.com/62320821/88682357-c9041980-d11c-11ea-9243-c6133a8a179e.png)

## Hasil nya :
### Halaman Login :

![image](https://user-images.githubusercontent.com/62320821/88685380-16ce5100-d120-11ea-97cb-e3fb2e61281a.png)

### Berhasil masuk ke halaman Login :

![image](https://user-images.githubusercontent.com/62320821/88685445-251c6d00-d120-11ea-803d-e6991a425ad7.png)

### Tambah Data :

![image](https://user-images.githubusercontent.com/62320821/88685484-306f9880-d120-11ea-91f6-c950ff539f35.png)

### Edit data :

![image](https://user-images.githubusercontent.com/62320821/88685550-3ebdb480-d120-11ea-81b3-3d857b6e0892.png)

![image](https://user-images.githubusercontent.com/62320821/88685593-4bdaa380-d120-11ea-8d17-aecf7311af7e.png)

### Hapus data :

![image](https://user-images.githubusercontent.com/62320821/88685634-572dcf00-d120-11ea-9d97-9340745cf311.png)
 