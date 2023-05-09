
# TTS Teks Penampil TTS Filter / Fungsi Modifikasi Batch Teks

## Daftar

---

[Fungsi filter TTS](#Fungsi-filter-TTS)

[Modifikasi Batch Teks](#Modifikasi-Batch-Teks)

[Fungsi Unduh Filter TTS](#Fungsi-Unduh-Filter-TTS)

[Unduh fungsi modifikasi batch](#Unduh-fungsi-modifikasi-batch)

[Cara menggunakan default](#Cara-menggunakan-default)

[Cara menggunakan makanan biasa 1](#Cara-menggunakan-makanan-biasa-1)

[Cara menggunakan makanan biasa 2](#Cara-menggunakan-makanan-biasa-2)

[Cara menggunakan makanan biasa 3](#Cara-menggunakan-makanan-biasa-3)

---

## Fungsi filter TTS

	Pengaturan Pengaturan -TTS
	
	Fungsi ini digunakan untuk memodifikasi karakter khusus atau frasa yang menjengkelkan selama pemutaran TTS.
	
	Fitur unduhan memungkinkan Anda untuk menambahkan beberapa pola yang telah dibuat pengembang terlebih dahulu dengan preferensi Anda.
	
	Filter dapat dibuat sederhana, tetapi menggunakan ekspresi reguler dapat mengubah struktur yang kompleks.

[Daftar](#Daftar)

---

## Modifikasi Batch Teks

	Pengaturan -Text Modifikasi Batch
	
	Fungsi ini adalah fitur yang menghapus beberapa karakter khusus, frasa yang menjengkelkan, atau perubahan pada huruf -huruf lain.
	
	Berbeda dengan filter TTS, modifikasi batch akan memodifikasi yang asli itu sendiri.
	
	Niat pertama kali diperkenalkan untuk ditambahkan untuk secara langsung memodifikasi kesalahan kesadaran yang sering setelah pengobatan OCR.
	
	Jika Anda mendaftar, Anda dapat memodifikasi / menghapus kalimat tertentu dalam dokumen.

[Daftar](#Daftar)

---

## Fungsi Unduh Filter TTS

	Ini adalah fitur yang memungkinkan Anda mengunduh filter TTS yang diproduksi oleh pengembang.
	
	Pengembangnya adalah orang Korea.
	
	Sebagian besar filter ditulis dalam bahasa Korea.
	
	Namun, jika Anda meminta Anda untuk menambahkan filter melalui fungsi pelaporan atau laporan telegram, Anda dapat menambahkannya kapan saja.
	
	Jika Anda berbicara tentang persyaratan di telegram, saya dapat membantu Anda dalam batas yang saya tahu.

[Daftar](#Daftar)

---

## Unduh fungsi modifikasi batch

	Anda dapat menerima teks modifikasi batch yang dihasilkan oleh pengembang.
	
	Pengembangnya adalah orang Korea.
	
	Modifikasi batch ditambahkan untuk meningkatkan kesalahan persepsi yang terjadi berulang kali setelah pengobatan OCR.
	
	Ini digunakan untuk memodifikasinya ketika diakui sebagai kata yang tidak ada di negara ini setelah pengakuan OCR.
	
	Jika Anda menggunakan fungsi laporan, Anda dapat memberikan filter dan modifikasi batch untuk masing -masing negara.

[Daftar](#Daftar)

---

## Cara menggunakan default

	Modifikasi filter atau batch TTS menggunakan mekanisme serupa.
	
	Metode default cukup sederhana.
	
	Klik kayu filter dan tombol.
	
	Ketika muncul di pop -ups, Anda dapat memasukkan teks untuk diubah di bidang teks.
	
	Untuk untuk menjadi tot fite memasukkan teks yang akan disimpulkan.
	
	Untuk mengubah tiga tanda seru menjadi satu, Anda dapat masuk sebagai berikut.
	
	dari: !!!
	
	Ke:!
	
	Seperti di atas, Anda dapat mengubah tiga tanda seru menjadi satu.
	
	Ini dapat dicegah untuk membaca tanda seru saat mendengarkan TTS.

[Daftar](#Daftar)

---

## Cara menggunakan makanan biasa 1

	Ekspresi reguler menyediakan metode mengubah karakter menggunakan pola tertentu.
	
	Misalnya, saya akan mengambil tiga tanda seru yang disebutkan dengan cara default.
	
	Bagaimana jika ada lebih dari tiga tanda seru?
	
	Jika Anda tidak memiliki makanan biasa, Anda perlu memasukkan dua hingga sepuluh satu per satu. Ini adalah tugas yang sangat menjengkelkan.
	
	Jika Anda menggunakan makanan biasa, Anda dapat mengonversi tanda seru dengan menentukan lebih dari n atau n.
	
	Kami telah menambahkan pintasan untuk menulis dengan mudah.
	
	1. Periksa penggunaan rutin.
	
	2. Dari! Masukkan tabel.
	
	3. Ulangi lebih dari satu kali pada karakter sebelumnya. (Jalan pintas)
	
	4. ke:!
	
	Jika Anda masuk seperti di atas, itu akan menjadi hasil sebagai berikut.
	
	dari:! {1,}
	
	Ke:!
	
	Jika Anda masuk seperti di atas, jika tanda seru diulang setidaknya sekali, Anda akan berubah ke satu tanda seru.

[Daftar](#Daftar)

---

## Cara menggunakan makanan biasa 2

	Saat Anda menggunakan makanan biasa, Anda mungkin ingin mengubah beberapa frasa dan hanya mengubah beberapa frasa.
	
	Misalnya, misalkan ada frasa seperti ini:
	
	AAABBB
	
	AAAABBB
	
	AAAABBBBBBBBB
	
	Seperti di atas, jumlah A dan jumlah B ada secara acak.
	
	Jika A dibiarkan sebelum nomor, A dapat digunakan sebagai berikut jika dia ingin mengubah B nanti.
	
	Arti +berarti bahwa karakter keluar berturut -turut.
	
	dari: (a+) b+
	
	Ke: $ 1s
	
	hasil :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Ekspresi reguler di horizontal () dapat dipertahankan menggunakan $ 1.
	
	Jika Anda ingin mempertahankan B pertama B, Anda dapat menulis sebagai berikut.
	
	dari: (a+) (b) b+
	
	Ke: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Ekspresi reguler di horizontal pertama () adalah $ 1 dan makanan reguler di horizontal kedua adalah $ 2.
	
	Ini bukan tata bahasa rendah bagi mereka yang menggunakan vcode.
	
	Jika Anda menerapkan fungsi ini, ini adalah fitur yang kuat yang dapat Anda dengarkan sebanyak mungkin.

[Daftar](#Daftar)

---

## Cara menggunakan makanan biasa 3

	Saya menjelaskan makanan reguler khusus di atas, jadi saya akan menjelaskan kunci pintasan reguler.
	
	.: pesan
	
	\ D: Angka
	
	+: Ulangi Ulangi
	
	Tekan tombol teks. Anda dapat melihat input ini.
	
	+ Berarti pengulangan.+ Mengacu pada beberapa karakter.
	
	Untuk pengulangan angka, Anda dapat memasukkan \ d+. Ini adalah filter yang memproses semua angka.
	
	Jika Anda mengekstrak teks dengan OCR, Anda dapat memasukkan sebagai berikut jika nomor halamannya mengganggu.
	
	\ D {1,3} Jika Anda melakukan ini, semua angka 1 ~ 999 akan dihapus.
	
	Jika Anda memiliki pertanyaan tambahan tentang makanan biasa, silakan hubungi kami melalui Telegrem.



[Daftar](#Daftar)

---


