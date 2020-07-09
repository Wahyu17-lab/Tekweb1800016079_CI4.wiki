![codeigniter](https://user-images.githubusercontent.com/62318181/87050836-00239100-c229-11ea-86aa-ad01d93d52ad.png)

CodeIgniter merupakan aplikasi sumber terbuka yang berupa kerangka kerja PHP dengan model MVC (Model, View, Controller) untuk membangun situs web dinamis dengan menggunakan PHP. CodeIgniter memudahkan pengembang web untuk membuat aplikasi web dengan cepat dan mudah dibandingkan dengan membuatnya dari awal.

Adapun langkah langkah dalam pembuatan form dengan framework  CI antara lain sebagai berikut :

1.	Install CodeIgniter versi 4, download file nya di https://codeigniter.com/ kemudian klik download.
2.	Kemudian Ekstrak file yang sudah di download dalam folder xampp dan masukan ke dalam htdocs dan ubah nama nya kali ini saya namai dengan CI4.

![1  extract ci](https://user-images.githubusercontent.com/62318181/87051844-4f1df600-c22a-11ea-9e98-fcb931970285.JPG)

3.	Untuk melihat apakah sudah terinstal atau belum menggunakan cmd dengan perintah seperti berikut :
        
![2 Capture](https://user-images.githubusercontent.com/62318181/87052320-d9fef080-c22a-11ea-9b88-9d991b6554d7.JPG)

4.	Kemudian membuat database yang akan digunakan pada pembuatan form, caranya dengan menghidupkan xampp lalu akse https://localhost/phpmyadmin, lalu buat database seperti kebutuhan form,  seperti gambar di bawah ini :

![5  dattabase](https://user-images.githubusercontent.com/62318181/87052624-2c401180-c22b-11ea-87dc-39f7a8c7f1f6.JPG)

5.	Setelah selesai membuat database , kita masuk kedalam folder yang kita ekstrak tadi, pada kali ini folder saya , saya beri nama CI4. Kemudian kita buka folder tersebut pada teks/kode  editor. Pada kali ini folder yang kita gunakan adalah app. Sebelum lanjut lebih dalam pada pembuatan  form  kita hubungkan dulu antara database dengan projek form kita dengan cara masuk pada folder app/config/database.php. sesuaikan database dg nama database yang kita buat , pada username diisi dengan root. 

![6  setdbphp](https://user-images.githubusercontent.com/62318181/87052853-7a551500-c22b-11ea-9792-3f01cec97a15.JPG)

6.	Kemudian kita buat models, dengan cara klik  kanan pada folder model lalu new file , pada kali ini saya menamai nya M_user.php, kita buat code seperti gambar dibawah ini :

![7  setting m_user](https://user-images.githubusercontent.com/62318181/87053101-c1dba100-c22b-11ea-9b5d-2c4420c4c4c3.JPG)

Dan pada function ini kita gunakan parameter email, password karna padaa model ini kita menggunakan email password untuk di cek atau login.

7.	Lalu kita buat controller untuk login dengan cara klik kanan pada folder controller lalu new file , kali ini file saya beri nama login.php kemudian masukkan kode seperti dibawah ini :

![8  set loginphp](https://user-images.githubusercontent.com/62318181/87053537-43333380-c22c-11ea-9496-e2a827c09e57.JPG)

8.	Lalu kita buat user form nya pada folder view , user form adalah tampilan form yang akan ditampilkam , buat kode seperti dibawah ini:

![9  set user_form](https://user-images.githubusercontent.com/62318181/87053929-b76dd700-c22c-11ea-904b-f73e38adbc36.JPG)

9.	Setelah itu untuk user form , kita buat method , yaitu dengan memasukkan kode seperti yang saya tandai  dibawah ini 

![10  a](https://user-images.githubusercontent.com/62318181/87054302-277c5d00-c22d-11ea-97c9-e1710179fa12.JPG)

Dimana method = “ post “ untuk mengirimkan data lalu untuk action =”<?= base_url(login/login_action); ?> action sendiri berfungsi untuk mengarahkan kemana form akan dituju.

10.	Lalu buat function login_action pada controller login , seperti dibawah ini :

![10  b](https://user-images.githubusercontent.com/62318181/87054610-8510a980-c22d-11ea-9a9e-633705a27ca7.JPG)

11.	Lalu buat user_view pada folder views , user_view berisi halaman yang dituju setelah berhasil login, lalu masukkan kode seperti dibawah ini :

![10  c](https://user-images.githubusercontent.com/62318181/87054813-c5702780-c22d-11ea-8638-a07ddb9add2d.JPG)

12.	Lalu kita buat controller untuk tampilan user_view pada folder controller , kali ini saya namai dengan nama user.php lalu masukkan kode seperti di bawah ini :

![10  d](https://user-images.githubusercontent.com/62318181/87055036-0405e200-c22e-11ea-92f3-e9adf3fafe02.JPG)

13.	Lalu kita buat fungsi logout dengan mengupdate beberapa code di user_view.php seperti dibawah ini :

![10  e](https://user-images.githubusercontent.com/62318181/87055431-85f60b00-c22e-11ea-955c-845d36dae5d9.JPG)

14.	Lalu masuk ke file login.php pada folder controller , kita buat function untuk logout seperti gambar dibawah ini 

![10  f](https://user-images.githubusercontent.com/62318181/87055575-bb025d80-c22e-11ea-90b0-730cf4bff880.JPG)

15.     Lalu setelah semua selesai kita jalankan dengan perintah php spark serve melalui cmd

Tampilan Login form

![10  g](https://user-images.githubusercontent.com/62318181/87056220-8511a900-c22f-11ea-93e9-e25f3b5d5564.JPG)

Tampilan Ketika ketika gagal Login karena username atau paswword salah.

![10  h](https://user-images.githubusercontent.com/62318181/87056451-dcb01480-c22f-11ea-918f-8b2b6aacf1d7.JPG)

Tampilan Berhasil Login

![10   j](https://user-images.githubusercontent.com/62318181/87056740-43353280-c230-11ea-8d3c-db4f262b7cd0.JPG)