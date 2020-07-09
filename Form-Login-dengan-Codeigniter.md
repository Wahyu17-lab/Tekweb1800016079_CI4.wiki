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

6.	Kemudian kita buat models, dengan cara klik  kanan pada folder model lalu new file , pada kali ini saya menamai nya M_user.php,, kita buat code seperti gambar dibawah ini :