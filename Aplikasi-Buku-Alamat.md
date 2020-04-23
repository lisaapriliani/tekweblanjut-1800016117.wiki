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
   * Selanjutnya Membuat Card Daftar Alamat. Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang 
     digunakan adalah Card, List, Icon, dan Button.

     ![import Mattolbar dan MatButtonModule](https://user-images.githubusercontent.com/62320758/80078812-9aa0fc00-8579-11ea-9ad1-98c32121e8df.PNG)

   * Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab 
     itu agar gambar bisa muncul kita perlu mondownload gambar dan menambahkan gambar dengan nama avatar.png agar gambar 
     tersebut muncul sebagai avatar pada list yang dibuat.
     ![8 Membuat Card Daftar Alamat (2)](https://user-images.githubusercontent.com/62320758/80079902-13ed1e80-857b-11ea-9cb2-4b629df98d69.PNG)

   * Lalu menambahkan css agar tampilan yang akan kita buat memiliki batas 100px di kanan dan kiri serta batas 50px di 
     atas dan bawah.

     ![8 Membuat Card Daftar Alamat (3)](https://user-images.githubusercontent.com/62320758/80080233-86f69500-857b-11ea-8257-a4fdbb0dd202.PNG)

   * Selanjutnya adalah pembuatan List Menu. List menu digunakan untuk menampilkan daftar menu dalam tampilan popup yang 
     muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah Detail, Edit, dan Delete. Kita 
     tambahkan kode HTML pada file app.component.html

     ![8 Membuat List Menu](https://user-images.githubusercontent.com/62320758/80080462-ddfc6a00-857b-11ea-996d-f02c5439fd6a.PNG) 

   *  Tambahkan kode pada pada app.module.ts seperti berikut ini:
      ![8(1)](https://user-images.githubusercontent.com/62320758/80081788-9bd42800-857d-11ea-8a5b-ad7ad961cf37.PNG)
      ![8(2)](https://user-images.githubusercontent.com/62320758/80081799-9ecf1880-857d-11ea-9767-ee179c5612e8.PNG)

8. Selanjutnya kita akan membuat Dialog Penambahan Alamat. Dialog ini akan muncul sebagai popup ketika akan menambahkan 
   alamat. Untuk menambahkan dialog ikuti langkah berikut:

   * Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts 
     ![9(2)](https://user-images.githubusercontent.com/62320758/80083029-587ab900-857f-11ea-9e3c-3f07cde236b1.PNG)

     ![9(1)](https://user-images.githubusercontent.com/62320758/80082883-28331a80-857f-11ea-9efd-a23a0f69b782.PNG)

9. Membuat Component baru untuk membuat desain dialog. Melalui layar cmd pastikan sudah mengarah pada project 
   Angular, tuliskan perintah : 

   > ng generate tambah-alamat

   ![ng generate tambah-alamat](https://user-images.githubusercontent.com/62320758/80083254-98da3700-857f-11ea-955a-ce7986c519f6.PNG)

   * Kita perlu menambahkan komponen TambahAlamatComponent karena tambah alamat ditampilkan sebagai Dialog pada atribut 
     EntryComponents yang ada pada app.module.ts.
     ![9(4)](https://user-images.githubusercontent.com/62320758/80084127-a9d77800-8580-11ea-8174-9738128ffbc1.PNG)

   * Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode 
     HTML berikut:

     ![9 Dialog Penambahan Alamat(3)](https://user-images.githubusercontent.com/62320758/80084671-616c8a00-8581-11ea-8ca3-d140a153875b.PNG)

   * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts
     ![9 Dialog Penambahan Alamat(4)](https://user-images.githubusercontent.com/62320758/80084919-be684000-8581-11ea-8727-a29b6c8983f9.PNG)

   * Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi 
     buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file 
     app.component.html.

     ![9 Dialog Penambahan Alamat(5)](https://user-images.githubusercontent.com/62320758/80085251-26b72180-8582-11ea-82c1-1396fb8bdad7.PNG)

10. Membuat dialog detail alamat
    * Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
      ![ng generate detail-alamat](https://user-images.githubusercontent.com/62320758/80085659-bc52b100-8582-11ea-898f-c992d49a9bef.PNG)

    * Tambahkan kode HTML berikut ini pada detail-alamat.component.html seperti berikut : 
      ![10 Dialog detail alamat component html(1)](https://user-images.githubusercontent.com/62320758/80085855-089df100-8583-11ea-9565-5e9fc2cb3835.PNG)

    * Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. Tambahkan komponen 
      DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

      ![10(1)](https://user-images.githubusercontent.com/62320758/80086319-b7dac800-8583-11ea-8812-aa59c4208200.PNG)
      ![10(2)](https://user-images.githubusercontent.com/62320758/80086312-b5786e00-8583-11ea-9ed8-64dbef96a5dd.PNG)

    * Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu, buka app.component.html lalu tambahkan 
      kode seperti berikut :

      ![10(3)](https://user-images.githubusercontent.com/62320758/80087215-0341a600-8585-11ea-9b65-a4c24db38f22.PNG)

11. Membuat Dialog Konfirmasi Hapus Data, dialog konfirmasi hapus dibuat untuk memastikan bahwa pengguna benar-benar yakin 
    akan menghapus data, bukan karena ketidaksengajaan.
    * membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. 

      > ng g c dialog-konfirmasi

      ![ng g c dialog konfirmasi](https://user-images.githubusercontent.com/62320758/80096112-4571e400-8593-11ea-9f1d-bc5a54d36c55.PNG)

   *  Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.

      ![11(2)](https://user-images.githubusercontent.com/62320758/80096867-81597900-8594-11ea-967d-77dfd27e2fbc.PNG)
      ![11(1)](https://user-images.githubusercontent.com/62320758/80096869-81f20f80-8594-11ea-8fb7-bb720b7d0c43.PNG)

   * Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
     ![11(4)](https://user-images.githubusercontent.com/62320758/80096860-7ef71f00-8594-11ea-9610-08b1ff75b31e.PNG)
     ![11(3)](https://user-images.githubusercontent.com/62320758/80096865-80c0e280-8594-11ea-9caf-18adb5049b52.PNG)

  *  tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html
     ![12(1)](https://user-images.githubusercontent.com/62320758/80097028-cda4b900-8594-11ea-9911-41d51160ba62.PNG)

  * tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna 
    menekan tombol Ya, Hapus!.

    ![12(3)](https://user-images.githubusercontent.com/62320758/80097290-41df5c80-8595-11ea-9f66-235b9ef1d2b3.PNG)

    ![12(4)](https://user-images.githubusercontent.com/62320758/80097287-3ee46c00-8595-11ea-9039-6b7cca925ecf.PNG)

12. Membuat API menggunakan Codeigniter

* Lakukan instalasi code igniter, code igniter dapat diunduh pada halaman codeigniter.com. Saya menggunakan codeigniter 
  yang telah disediakan, Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi 
  file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

  ![ss rest-apii](https://user-images.githubusercontent.com/62320758/80098745-971c6d80-8597-11ea-9d0f-3d6133523f27.PNG)

13. Mengatur Koneksi HTTP Angular

   * kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

     ![14(1)](https://user-images.githubusercontent.com/62320758/80099054-0abe7a80-8598-11ea-8874-8ef15f4ded8b.PNG)

     ![14(2)](https://user-images.githubusercontent.com/62320758/80099042-05f9c680-8598-11ea-9bfc-580dc98162c9.PNG)

14. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui layar console atau cmd

    ![ng g service api2](https://user-images.githubusercontent.com/62320758/80099254-5d983200-8598-11ea-886f-f1b3988c8fc0.PNG)

15. Selanjutnya adalah membuat fungsi pada api.service.ts, tulis kode agar menjadi seperti tampilan berikut:

    ![13(1)](https://user-images.githubusercontent.com/62320758/80099856-558cc200-8599-11ea-9da3-8bb767b33bea.PNG)

   * Selanjutnya memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file 
     app.component.ts.

     ![13(2)](https://user-images.githubusercontent.com/62320758/80100054-9c7ab780-8599-11ea-960a-9fd784c7cc9b.PNG)
     ![13(3)](https://user-images.githubusercontent.com/62320758/80100293-f54a5000-8599-11ea-93a0-c003d9eb852c.PNG)

   * Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi 
     ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut 
     memanggil this.api yang sudah dibuat pada tahap 4. 

   * Untuk memastikan api telah berjalan maka buka http://localhost/rest-api/index.php/api/status atau melalui console 
     pada browser dengan Ctrl + shift + i.
    ![status OK](https://user-images.githubusercontent.com/62320758/80100840-b8cb2400-859a-11ea-980f-fb6806dfa8ff.PNG)

16. Menampilkan Data Server
    * Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data  pada Mysql database. Buka aplikasi 
      Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.Disini 
      saya menggunakan SQLyog untuk membuat data agar membudahkan input data.

      ![tampilan database](https://user-images.githubusercontent.com/62320758/80102015-6559d580-859c-11ea-844f-02718cbbf218.PNG)

 17. Buatlah data contoh dengan mengeksekusi kode sql berikut ini

     > INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

18. Buka file pada application/config/database.php melalui kode editor dan isikan buku_alamat pada atribut database sesuai 
    dengan nama database yang sudah kita buat pada langkah pertama

    ![database dot php](https://user-images.githubusercontent.com/62320758/80102705-59224800-859d-11ea-9514-409c9e6f2d46.PNG)

19. Menampilkan Data pada Aplikasi Angular
    * update file api.service.ts sehingga menjadi seperti kode berikut:

      ![apisevi](https://user-images.githubusercontent.com/62320758/80103231-1ca31c00-859e-11ea-8219-dae37d62bdc9.PNG)

    * Update file app.component.ts

      ![sadvfd](https://user-images.githubusercontent.com/62320758/80103519-8b807500-859e-11ea-85fb-e304bd47c113.PNG)

    * Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan 
      memeriksa Network pada Browser.

      ![ntwrk](https://user-images.githubusercontent.com/62320758/80104295-f337bf80-85a0-11ea-90cf-dc215414262a.PNG)

    * update file app.component.html sehingga seperti pada kode berikut:

      ![matlis](https://user-images.githubusercontent.com/62320758/80104626-a43e5a00-85a1-11ea-9b10-27f15da92bc7.PNG)

20. Menambahkan Data Baru

    * buka file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

      ![sacve](https://user-images.githubusercontent.com/62320758/80105008-2c246400-85a2-11ea-8c68-8fdc7737701c.PNG)

    * buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
      ![simpandata](https://user-images.githubusercontent.com/62320758/80105301-989f6300-85a2-11ea-8e9a-d1fce598935e.PNG)

    * buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

      ![15 component dot html](https://user-images.githubusercontent.com/62320758/80105580-fcc22700-85a2-11ea-828b-b622531cd687.PNG)

    * tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
      ![15 app component dot ts](https://user-images.githubusercontent.com/62320758/80105759-32ffa680-85a3-11ea-8b3e-ee2925bd45cd.PNG)

21. Membuat List Daftar Alamat Otomatis Diperbarui

   * Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan 
     sesuaikan kode menjadi seperti dibawah ini:

     ![16 detail alamat component ts](https://user-images.githubusercontent.com/62320758/80105952-6b9f8000-85a3-11ea-8a26-5819acbb9025.PNG)

22. Menampilkan Data
    * sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html

      ![17 app component html (1) tambahan item](https://user-images.githubusercontent.com/62320758/80106366-f5e7e400-85a3-11ea-846e-2e5f4838ee25.PNG)

    * buka file app.component.ts dan sesuaikan kode dengan kode berikut:

      ![det](https://user-images.githubusercontent.com/62320758/80106843-93431800-85a4-11ea-8841-aa8ea2fe7f2e.PNG)

   * buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

    ![ghj](https://user-images.githubusercontent.com/62320758/80107128-e7e69300-85a4-11ea-89b6-cc9c3346b9b8.PNG)

   * buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
     ![16 app component html{{data nama,alamat dll}}](https://user-images.githubusercontent.com/62320758/80107302-19f7f500-85a5-11ea-8ef1-5177863ecd8a.PNG)

   * buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi 
     dengan parameter item (editAlamat(item)).
     ![17 app component html (1) tambahan item](https://user-images.githubusercontent.com/62320758/80107568-6e02d980-85a5-11ea-8b5d-b74b07f7bfe4.PNG)

   * sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

     ![17 app component ts editAlamat](https://user-images.githubusercontent.com/62320758/80107693-9c80b480-85a5-11ea-9310-0dfcaa9d3463.PNG)

  * sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

    ![17 tambah-alamat componentts](https://user-images.githubusercontent.com/62320758/80108110-216bce00-85a6-11ea-952a-8fa41529ce58.PNG)

23. Menghapus Data
   * Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode 
     sehigga menjadi seperti berikut:

     ![konfir](https://user-images.githubusercontent.com/62320758/80108417-7a3b6680-85a6-11ea-8a90-14412ff3f49c.PNG)

   * Pastikan perintah hapus pada tombol sudah dilengkapi dengan parameter id data.

     ![xzs](https://user-images.githubusercontent.com/62320758/80108921-12d1e680-85a7-11ea-9b51-78aabe7fed69.PNG)

24. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. 
    Jalankan perintah berikut ini:
 
    > ng build --base-href ./

    ![dist](https://user-images.githubusercontent.com/62320758/80109420-ab686680-85a7-11ea-9a59-4a7e48be33a1.PNG)

25. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. 
    Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil 
    didistribusikan dalam web.
    ![hhh](https://user-images.githubusercontent.com/62320758/80109812-27fb4500-85a8-11ea-9e58-1d0997bc962e.PNG)

26. Lalu push ke github
    ![gittttttttt](https://user-images.githubusercontent.com/62320758/80122908-63057480-85b8-11ea-90a0-0e877d30f8e4.PNG)



























 










    







  


 

     




