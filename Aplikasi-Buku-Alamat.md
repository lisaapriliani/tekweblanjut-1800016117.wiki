![angular](https://user-images.githubusercontent.com/62320758/80058444-77fbec80-8553-11ea-8425-e327e2728937.png) ![php](https://user-images.githubusercontent.com/62320758/80058449-79c5b000-8553-11ea-8cbb-83c0c1b60288.png)


Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.

## Langkah-langkah pembuatannya yaitu sebagai berikut :

1. Install Node JS dan Angular. Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan 
   Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io
2. Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi 
   Terminal jika menggunakan Linux. Tulislah perintah berikut:
   > ng new buku-alamat

   Pastikan perangkat Anda terhubung internet saat membuat proyek Angular baru. Ada beberapa paket yang mengharuskan 
   perangkat terhubung dengan internet.Perintah tersebut akan menghasilkan output Would you like to add Angular routing? 
   (y/N). 
   Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
   Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. 
   Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.
   Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

   ![ng new buku-alamat](https://user-images.githubusercontent.com/62320758/80058852-96161c80-8554-11ea-8e38-4b7aa63fa8c0.PNG)

3. Lalu kita masuk ke folder yang telah dibuat dengan mengetikan perintah pada cmd
   > cd buku-alamat     

   ![cd buku-alamat](https://user-images.githubusercontent.com/62320758/80059177-7b907300-8555-11ea-9880-bc7550ca1ae6.PNG)

4. Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah
   > ng serve       

   ![ng serve](https://user-images.githubusercontent.com/62320758/80059182-7d5a3680-8555-11ea-958d-c460ced32f52.PNG)

5. Buka browser dan arahkan ke alamat localhost:4200. 
   ![localhost4200](https://user-images.githubusercontent.com/62320758/80059422-256fff80-8556-11ea-8dd6-55b2e07f6a54.PNG)

6. Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan 
   framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi 
   membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll. Material desain dapat diakses 
   melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

> ng add @angular/material

   ![add angular-material](https://user-images.githubusercontent.com/62320758/80059685-bcd55280-8556-11ea-9edc-b793f21259d1.PNG)

   lalu pilih tema yang telah disediakan, MD memberikan 4 pilihan tema yang dapat kita pilih.

7. Selanjutnya kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
   * Memasukkan modul komponen Material Desain kedalam modul app.module.ts
     Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
     ![import Mattolbar dan MatButtonModule](https://user-images.githubusercontent.com/62320758/80060372-91536780-8558-11ea-99d8-3820cecd7474.PNG)


   * Memasukkan komponen desain pada app.component.html

     ![html matttolbar](https://user-images.githubusercontent.com/62320758/80060621-38380380-8559-11ea-9212-ec491c01c883.PNG)
     
   * Tambahkan CSS pada file app.component.css seperti berikut :

     ![app component dot css](https://user-images.githubusercontent.com/62320758/80060886-e17ef980-8559-11ea-8ddd-be9cfe32d9be.PNG)


     




