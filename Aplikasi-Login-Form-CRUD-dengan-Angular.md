# Membuat Front end (Angular)
### Pertama - tama kita membuat project terlebih dahulu dengan menggunakan cmd lalu tuliskan perintah **`ng new Login Form CRUD - Angular`** , selanjutnya pilihlah yang `CSS`. 
### Kemudian jika menggunakan Windows buka cmd masuk ke dalam project dengan perintah **`cd Login Form CRUD - Angular`**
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

Buka file login.component.html, dan sesuai kan kode seperti gambar di bawah ini :
![image](https://user-images.githubusercontent.com/62320821/88677027-ffd73100-d116-11ea-8bc1-d05545a4433c.png)

Hasil kode di atas, sebagai berikut :


