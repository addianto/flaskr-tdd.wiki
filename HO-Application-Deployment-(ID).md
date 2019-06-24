# Hands-on: Application Deployment (ID)

> Deploying a Web app on AWS Elastic Beanstalk.

## Daftar Isi

1. [Tujuan Pembelajaran](#tujuan-pembelajaran)
1. [Pengantar](#pengantar)
1. [Prasyarat](#prasyarat)
1. [Persiapan Awal Kode Sumber](#persiapan-awal-kode-sumber)
1. [Drag-n-Drop Deployment di AWS Elastic Beanstalk](#drag-n-drop-deployment-di-aws-elastic-beanstalk)
1. [Checklist Pencapaian Pembelajaran](#checklist-pencapaian-pembelajaran)
1. [Lisensi](#lisensi)

## Tujuan Pembelajaran

Dengan mengikuti dan mengerjakan sesi _hands-on_ ini, kamu diharapkan dapat:

- Mengetahui layanan AWS Elastic Beanstalk.
- Mengoperasikan antarmuka laman manajemen AWS Elastic Beanstalk.
- Menyiapkan _environment_ aplikasi Web di AWS Elastic Beanstalk.
- Melakukan _deploy_ aplikasi Web melalui AWS Elastic Beanstalk.

## Pengantar

AWS Elastic Beanstalk adalah salah satu layanan model PaaS yang ditawarkan oleh
Amazon untuk mempermudah proses _deployment_ aplikasi dan layanan Web di
infrastruktur _cloud_ milik Amazon. Pengguna layanan _cloud_ dapat menyajikan
aplikasi dan layanan Web mereka tanpa harus menyiapkan infrastrukturnya (misal:
VM, _load balancer_, _database_, CDN) terlebih dahulu. Penyedia layanan _cloud_
telah menyediakan sebuah _platform_ lengkap dengan kebutuhan-kebutuhan yang umum
diperlukan sebuah aplikasi dan layanan Web. Dengan kemudahan tersebut,
akan ada aturan atau konvensi yang perlu diikuti oleh pengguna supaya aplikasi
dan layanan Web mereka dapat berjalan di _platform_ penyedia layanan.

> Contoh: Pada penyedia layanan PaaS [Heroku](https://www.heroku.com), salah
> satu konvensi yang ditetapkan oleh penyedia layanan agar kode aplikasi Web
> dapat dibangun (_build_) dan berjalan di Heroku adalah ketersediaan berkas
> `Procfile` di _root_ folder kode sumber yang diunggah.

AWS Elastic Beanstalk cukup fleksibel dalam menyediakan _platform_ kepada
pengguna. Pengguna tidak dibatasi oleh _platform_ yang telah ditawarkan, namun
juga diberikan kemampuan untuk mengubah konfigurasi hingga melakukan kustomisasi
_platform_ agar lebih sesuai dengan kebutuhan aplikasi dan layanan Web yang akan
disajikan. Tidak hanya itu, AWS Elastic Beanstalk juga dapat diintegrasikan
dengan layanan CI/CD yang ditawarkan Amazon seperti AWS CodeBuild dan
CodePipeline.

Dalam sesi _hands-on_ ini, kamu sebagai pengguna akan mencoba langsung bagaimana
menggunakan AWS Elastic Beanstalk untuk _deploy_ sebuah aplikasi Web sederhana
dengan kode sumber terbuka bebas (_open-source_).

## Prasyarat

Sebelum memulai _hands-on_ ini, ada beberapa hal yang perlu kamu persiapkan
terlebih dahulu:

- Punya akun [GitHub](https://github.com) dan tidak asing dengan penggunaan
  `git`.
  - Jika kamu masih asing dengan [`git`](https://en.wikipedia.org/wiki/Git),
  atau [_version control_](https://en.wikipedia.org/wiki/Version_control)
  secara umum, pengajar sarankan kamu langsung mempraktikan beberapa perintah
  dasar `git`. Laman [Learn Git di situs Atlassian](https://www.atlassian.com/git)
  dapat menjadi acuan untuk bahan bacaan sekaligus latihan pengoperasian `git`.
- Pasang Python minimal versi 3.6 dan pastikan kamu bisa memanggil perintah
  `python` dan `pip` dalam _shell_ (Windows: `cmd`; Unix-based: `bash`) di
  sistem operasi yang kamu gunakan.

Jika sudah merasa siap, silakan lanjut ke bagian awal dari _hands-on_, yaitu
menyiapkan kode sumber yang akan di-_deploy_.

## Persiapan Awal Kode Sumber

Pada sesi _hands-on_ ini, kamu akan melakukan _deploy_ sebuah aplikasi Web
sederhana bernama Flaskr. Aplikasi ini merupakan sebuah contoh _microblog_
seperti Twitter. Fiturnya hanyalah membuat pesan singkat dan mempublikasikannya
secara daring (_online_). Kode sumber Flaskr dapat dilihat pada _branch_
`fga-handson` di repositori GitHub [addianto/flaskr-tdd](https://github.com/addianto/flaskr-tdd/tree/fga-handson).

> Catatan: Contoh repositori di atas merupakan pengembangan lebih lanjut dari
> [tutorial resmi penggunaan _framework_ Flask](https://github.com/pallets/flask/tree/1.0.2/examples/tutorial).
> dengan penerapan TDD yang diambil dari repositori [mjhea0/flaskr-tdd](https://github.com/mjhea0/flaskr-tdd)
> dan modifikasi kode sumber agar sesuai dengan konvensi _platform_ di AWS
> Elastic Beanstalk.

Langkah-langkah latihan yang perlu kamu lakukan adalah sebagai berikut:

1. Buat salinan (_fork_) dari repositori [addianto/flaskr-tdd](https://github.com/addianto/flaskr-tdd/tree/fga-handson)
   ke akun GitHub milikmu. Kamu akan memiliki salinan kode sumber Flaskr
   tersimpan di repositori GitHub milikmu.
1. Lihat laman repositori kode sumber Flaskr yang telah disalin ke akun GitHub
   kamu, lalu tekan tombol **Clone or download** dan salin tautan URL _clone_
   yang muncul.
1. Buka _shell_ lalu panggil perintah `git clone` untuk membuat salinan
   kode sumber Flaskr dari repositori GitHub milikmu ke suatu lokasi di komputer
   pribadi.
1. Masuk ke dalam folder yang menyimpan hasil pemanggilan perintah `git clone`.
   Kemudian di dalam folder tersebut, atur supaya _branch_ aktif di repositori
   lokal mengacu ke _branch_ `fga-handson` menggunakan perintah `git checkout`.

   > Tips: Dua langkah terakhir dapat dilakukan hanya dengan satu kali
   > pemanggilan perintah `git`, yaitu: `git clone -b fga-handson URL_REPOSITORI`.
   > Perintah tersebut akan membuat salinan repositori Git dari `URL_REPOSITORI`,
   > lalu otomatis membuat _branch_ aktif di salinan lokal menunjuk ke _branch_
   > `fga-handson`.

Sekarang kamu sudah memiliki salinan kode sumber Flaskr. Langkah selanjutnya
adalah membuat [_application source bundle_](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/applications-sourcebundle.html)
yang akan diunggah ke AWS Elastic Beanstalk. _Bundle_ adalah sebuah berkas
arsip yang mengandung kode sumber beserta konfigurasi aplikasi. Pembuatannya
cukup mudah, yaitu melalui pemanggilan perintah `git archive`. Contoh:

```bash
$ git archive -v -o flaskr-tdd-source.zip --format=zip HEAD
```

Contoh pemanggilan di atas akan membuat sebuah berkas ZIP baru bernama `flaskr-tdd-source.zip`
yang mengandung berkas-berkas **versi terkini** dalam repositori Git lokal
yang sedang dibuka oleh _shell_. Jika sudah membuat _bundle_, kamu sudah siap
untuk mencoba _deploy_ melalui AWS Elastic Beanstalk. Silakan lanjut ke
instruksi selanjutnya.

## Drag-n-Drop Deployment di AWS Elastic Beanstalk

_Drag-n-drop deployment_ adalah istilah yang penulis karang untuk menggambarkan
secara singkat mekanisme _deployment_ sederhana yang ditawarkan di AWS Elastic
Beanstalk, yaitu dengan mengunggah _bundle_ yang mengandung keseluruhan kode
sumber aplikasi melalui _browser_.

1. Buka laman [Elastic Beanstalk Management](https://ap-southeast-1.console.aws.amazon.com/elasticbeanstalk/home)
   dan tekan tombol **Create New Application** yang terletak di pojok kanan
   atas laman.

   ![Cuplikan laman dapan Elastic Beanstalk Management](images/beanstalk_create_new_application.png)
1. Setelah tombol tersebut ditekan, akan muncul kotak _popup_ yang mengandung
   _form_ isian yang meminta keterangan nama aplikasi. Silakan diisi dengan
   nama aplikasi yang akan di-_deploy_.

   ![Cuplikan kotak _popup_ ketika membuat aplikasi baru](images/beanstalk_create_new_application_modal.png)

   > Catatan: Contoh di atas memasukkan sebuah buah _tag_, yaitu `project`.
   > _Tag_ tersebut hanyalah label yang melambangkan aplikasi ini adalah bagian
   > dari proses pembelajaran dalam program DTS-FGA Cloud Computing tahun 2019.
1. Kamu akan melihat daftar **Environments** yang saat ini seharusnya masih
   kosong. Tekan tombol **Actions** untuk memunculkan kotak _dropdown_, lalu
   pilih **Create environment**.

   ![Cuplikan laman daftar _environments_](images/beanstalk_environments.png)
1. Di laman pemilihan **environment tier**, pilih **Web server environment**,
   lalu tekan tombol **Select**.

   ![Cuplikan laman pemilihan *environment tier*](images/beanstalk_environment_tier.png)
1. Di laman pembuatan **Web server environment**, isi informasi yang dibutuhkan
   oleh Elastic Beanstalk. Sebagai contoh:
     - Application Name: Flaskr
     - Environment: `Flaskr-development`
     - Domain: _biarkan kosong_ (**Leave blank for autogenerated value**)
     - Description: _silakan diisi dengan bebas_
     - Platform: **Preconfigured Platform** - **Python**
     - Application Code: **Upload your code**
1. Pastikan opsi **Upload your code** telah dipilih, lalu tekan tombol
   **Upload**. Akan muncul _form_ baru di panel samping. Isi _form_
   tersebut dengan isian berikut:
     - Source code origin: **Local file** - pilih berkas ZIP berisi
     kode sumber aplikasi
     - Version label: _silakan diisi dengan bebas_

   ![Cuplikan _form_ penunggahan arsip kode sumber](images/beanstalk_upload_code.png)

   Jika *form* telah dilengkapi, unggah arsip kode sumber lalu tekan tombol
   **Create environment**.

1. Harap menunggu beberapa saat hingga proses pembuatan _environment_ selesai.

   ![Cuplikan proses pembuatan _environment_](images/beanstalk_creating.png)
1. Apabila tampilan laman **Dashboard** telah menunjukkan status **Health**
   menjadi **OK**, catat tautan URL di atas laman (tepatnya setelah
   **Environment ID**) lalu coba tekan tautan tersebut membuka aplikasi yang
   telah di-_deploy_.

   ![Cuplikan tampilan **dashboard**](images/beanstalk_dashboard.png)

1. Apabila tidak terjadi masalah di sisi server, maka tampilan _browser_ kamu
   seharusnya menyerupai cuplikan pada gambar di bawah. Jika serupa, maka selamat!
   Kamu telah berhasil melakukan _deploy_ aplikasi Web sederhana menggunakan
   Elastic Beanstalk.

   ![Cuplikan tampilan aplikasi Web setelah _deploy_](images/beanstalk_running_flaskr.png)

## *Checklist* Pencapaian Pembelajaran

- [ ] Paham konsep _deployment_ melalui PaaS.
- [ ] Mampu menggunakan antarmuka laman Elastic Beanstalk Management.
- [ ] Berhasil _deploy_ contoh aplikasi Web ke AWS Elastic Beanstalk.

## Lisensi

Materi _hands-on_ ini disusun oleh [Daya Adianto](https://github.com/addianto)
dalam rangka persiapan materi Cloud Computing program Digital Talent Scholarship
Fresh Graduate Academy (DTS-FGA) Kementrian Komunikasi & Informatika
(Kemenkominfo) Republik Indonesia tahun 2019. Dokumen _hands-on_ dapat disebarluaskan
di bawah lisensi [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
