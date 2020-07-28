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

