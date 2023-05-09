
# TTS Teks Penonton TTS Fungsi Penapis / Teks Pengubahsuaian Batch

## Senarai

---

[Fungsi penapis TTS](#Fungsi-penapis-TTS)

[Pengubahsuaian batch teks](#Pengubahsuaian-batch-teks)

[Fungsi muat turun penapis TTS](#Fungsi-muat-turun-penapis-TTS)

[Muat turun fungsi pengubahsuaian batch](#Muat-turun-fungsi-pengubahsuaian-batch)

[Cara Menggunakan Lalai](#Cara-Menggunakan-Lalai)

[Cara Menggunakan Makanan Biasa 1](#Cara-Menggunakan-Makanan-Biasa-1)

[Cara Menggunakan Makanan Biasa 2](#Cara-Menggunakan-Makanan-Biasa-2)

[Cara menggunakan makanan biasa 3](#Cara-menggunakan-makanan-biasa-3)

---

## Fungsi penapis TTS

	Tetapan -TTS Penetapan Penapis
	
	Fungsi ini digunakan untuk mengubah suai watak khas atau frasa yang menjengkelkan semasa main balik TTS.
	
	Ciri muat turun membolehkan anda menambah beberapa corak yang dibuat oleh pemaju terlebih dahulu untuk keutamaan anda.
	
	Penapis boleh dibuat dengan mudah, tetapi menggunakan ungkapan biasa boleh mengubah struktur kompleks.

[Senarai](#Senarai)

---

## Pengubahsuaian batch teks

	Tetapan -Pengubahsuaian batch teks
	
	Fungsi ini adalah ciri yang menghilangkan beberapa watak khas, frasa yang menjengkelkan, atau perubahan kepada huruf lain.
	
	Tidak seperti penapis TTS, pengubahsuaian batch akan mengubahsuai asalnya sendiri.
	
	Hasrat pertama kali diperkenalkan untuk ditambah untuk mengubahsuai kesilapan kesedaran yang kerap selepas rawatan OCR.
	
	Jika anda memohon, anda boleh mengubah suai / memadam ayat tertentu dalam dokumen.

[Senarai](#Senarai)

---

## Fungsi muat turun penapis TTS

	Ini adalah ciri yang membolehkan anda memuat turun penapis TTS yang dihasilkan oleh pemaju.
	
	Pemaju adalah Korea.
	
	Kebanyakan penapis ditulis dalam bahasa Korea.
	
	Walau bagaimanapun, jika anda meminta anda menambah penapis melalui fungsi pelaporan atau laporan Telegram, anda boleh menambahkannya pada bila -bila masa.
	
	Jika anda bercakap tentang keperluan di telegram, saya dapat membantu anda dalam had yang saya tahu.

[Senarai](#Senarai)

---

## Muat turun fungsi pengubahsuaian batch

	Anda boleh menerima teks pengubahsuaian batch yang dihasilkan oleh pemaju.
	
	Pemaju adalah Korea.
	
	Pengubahsuaian batch ditambah untuk meningkatkan kesilapan persepsi yang berlaku berulang kali selepas rawatan OCR.
	
	Ia digunakan untuk mengubahnya apabila ia diiktiraf sebagai perkataan yang tidak di negara ini selepas pengiktirafan OCR.
	
	Jika anda menggunakan fungsi laporan, anda boleh menyediakan penapis dan pengubahsuaian batch untuk setiap negara.

[Senarai](#Senarai)

---

## Cara Menggunakan Lalai

	TTS penapis atau pengubahsuaian batch menggunakan mekanisme yang sama.
	
	Kaedah lalai agak mudah.
	
	Klik kayu dan butang penapis.
	
	Apabila ia muncul dalam pop -up, anda boleh memasukkan teks untuk menukar dalam medan teks.
	
	Untuk ke Tot Fite memasuki teks yang akan disimpulkan.
	
	Untuk menukar tiga tanda seru ke dalam satu, anda boleh memasuki seperti berikut.
	
	Dari: !!!
	
	Ke :!
	
	Seperti di atas, anda boleh menukar tiga tanda seru kepada satu.
	
	Ini boleh dicegah daripada membaca tanda seru apabila mendengar TTS.

[Senarai](#Senarai)

---

## Cara Menggunakan Makanan Biasa 1

	Ekspresi biasa menyediakan kaedah menukar aksara menggunakan corak tertentu.
	
	Sebagai contoh, saya akan mengambil tiga tanda seru yang disebut dengan cara lalai.
	
	Bagaimana jika terdapat lebih daripada tiga tanda seru?
	
	Jika anda tidak mempunyai makanan biasa, anda perlu memasukkan dua hingga sepuluh satu demi satu. Ini adalah tugas yang sangat menjengkelkan.
	
	Jika anda menggunakan makanan biasa, anda boleh menukar tanda seru dengan menentukan lebih daripada n atau n.
	
	Kami telah menambah jalan pintas untuk menulis mudah.
	
	1. Periksa penggunaan biasa.
	
	2. Dari! Masukkan jadual.
	
	3. Ulangi lebih daripada sekali dalam watak sebelumnya. (Pintasan)
	
	4. Ke :!
	
	Jika anda masuk seperti di atas, ia akan menjadi hasil seperti berikut.
	
	dari :! {1,}
	
	Ke :!
	
	Jika anda masuk seperti di atas, jika tanda seru diulang sekurang -kurangnya sekali, anda akan berubah menjadi satu tanda seru.

[Senarai](#Senarai)

---

## Cara Menggunakan Makanan Biasa 2

	Apabila anda menggunakan makanan biasa, anda mungkin mahu menukar beberapa frasa dan hanya menukar beberapa frasa.
	
	Sebagai contoh, katakan ada frasa seperti ini:
	
	Aaabbb
	
	Aaaabbb
	
	AAAABBBBBBBBBBB
	
	Seperti di atas, bilangan A dan bilangan B secara rawak wujud.
	
	Jika A dibiarkan sebelum nombor, A boleh digunakan seperti berikut jika dia mahu menukar B kemudian.
	
	Makna +bermakna watak itu keluar berturut -turut.
	
	dari: (a+) b+
	
	Ke: $ 1s
	
	Hasilnya:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Ekspresi biasa dalam mendatar () dapat dikekalkan menggunakan $ 1.
	
	Jika anda ingin menyimpan B pertama B, anda boleh menulis seperti berikut.
	
	dari: (a+) (b) b+
	
	Ke: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Ekspresi biasa dalam mendatar pertama () adalah $ 1 dan hidangan biasa dalam mendatar kedua ialah $ 2.
	
	Ini bukan tatabahasa yang rendah bagi mereka yang menggunakan VCode.
	
	Jika anda menggunakan fungsi ini, ia adalah ciri yang kuat yang boleh anda dengar sebanyak mungkin.

[Senarai](#Senarai)

---

## Cara menggunakan makanan biasa 3

	Saya menerangkan hidangan biasa khas di atas, jadi saya akan menerangkan kunci pintasan biasa.
	
	.: Mesej
	
	\ D: Nombor
	
	+: Ulangi ulangi
	
	Tekan butang Teks. Anda dapat melihat input ini.
	
	+ Bermaksud pengulangan.+ Merujuk kepada beberapa aksara.
	
	Untuk pengulangan nombor, anda boleh memasukkan \ d+. Ini adalah pemprosesan penapis semua nombor.
	
	Jika anda mengekstrak teks dengan OCR, anda boleh memasukkan seperti berikut jika nombor halaman menjengkelkan.
	
	\ d {1,3} Jika anda melakukan ini, semua nombor 1 ~ 999 akan dikeluarkan.
	
	Sekiranya anda mempunyai pertanyaan tambahan mengenai makanan biasa, sila hubungi kami melalui Telegrem.



[Senarai](#Senarai)

---


