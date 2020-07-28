# Membuat Front end (Angular)
### Pertama - tama kita membuat project terlebih dahulu dengan menggunakan cmd lalu tuliskan perintah **`ng new Login Form CRUD - Angular`** , selanjutnya pilihlah yang `CSS`. 
### Kemudian jika menggunakan Windows buka cmd masuk ke dalam project dengan perintah **`cd Login Form CRUD - Angular`**
### Selanjutnya jalankan perintah untuk memasang Material Design
    **`ng add @angular/material`**
### Kemudian buatlah file pada `material.ts` dan masukan kode berikut :

![image](https://user-images.githubusercontent.com/62320821/88674861-84748000-d114-11ea-917b-ecd9497c005d.png)
![image](https://user-images.githubusercontent.com/62320821/88674875-88080700-d114-11ea-87f0-c37faf62c2f3.png)

### Membuat Login 
dengan cara masuk ke dalam project kemudian ketikkan perintah `ng generate component Login` , maka hasilnya :
![image](https://user-images.githubusercontent.com/62320821/88675037-b71e7880-d114-11ea-888b-4e62bab43fa8.png)

### Mengatur routing
Buka app.routing-module.ts kemudian import LoginComponent dan TodoComponent, lalu tambahkan objek route di dalam routes sehingga menjadi seperti ini :