# Gaussian Bayes Classifier

## Pengantar

Naive Bayes dapat digunakan pada atribut bernilai riil atu kontinya, pada umumnya diasumsikan berdistribusi Gaussian. Perpanjangan dari Naive Bayes ini dinamakan Gaussian Naive Bayes. Fungsi lain dapat digunakan untuk mengestimasi distribusi data, namun distribusi Gaussian atau Normal merupakan cara termudah untuk dikerjakan karena hanya perlu mengestimasi rataan dan deviasi standar dari data pelatihan.

## Representasi yang Digunakan

Sebelumnya di Naive Bayes, kita menghitung probabilitas untuk nilai masukan setiap kelas menggunakan frekuensi. Dengan nilai riil atau kontinyu, kita dapat menghitung rataan dan deviasi standar dari nilai masukan (x) untuk tiap kelas untuk merangkum distribusi. Artinya, selain probabilitas untuk setiap kelas, kita juga harus menyimpan **rataan** dan **deviasi standar** untuk setiap variabel input untuk setiap kelas.

**Rataan** adalah nilai yang didapat dari akumulasi seluruh data per banyaknya data.

![Rumus 11](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/11.png)

**Deviasi** secara umum merupakan jarak antara sebuah data dengan rataannya. Deviasi terbentuk dari varian atau ragam. **Varian**  sendiri merupakan rataan dari akumulasi pangkat dua selisih data dari rataannya. **Deviasi standar** merupakan bentuk standar dari deviasi atau akar pangkat dua dari varian.

![Rumus 12](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/12.png)

Ilustrasi:

![Pengukuran tinggi anjing untuk mengetahui rataanya](https://www.mathsisfun.com/data/images/statistics-dogs-graph.gif "Pengukuran tinggi anjing untuk mengetahui rataanya")

![Plotting rataan kembali](https://www.mathsisfun.com/data/images/statistics-dogs-mean.gif "Plotting rataan kembali")

![Perhitungan selisih dari rataanya untuk varian](https://www.mathsisfun.com/data/images/statistics-dogs-deviation.gif "Perhitungan selisih dari rataanya untuk varian")

![Setelah mendapatkan varian kita bisa mendapatkan deviasi standar](https://www.mathsisfun.com/data/images/statistics-standard-deviation.gif "Setelah mendapatkan varian kita bisa mendapatkan deviasi standar")

## Pembelajaran Naive Bayes

Pembelajaran model Naive Bayes dari data latih cepat. Pelatihan cepat karena hanya probabilitas tiap kelas dan probabilitas tiap kelas terhadap nilai masukan yang berbeda yang dihitung. Tak ada koefisien yang perlu disesuaikan untuk prosedur optimasi

### Perhitungan Probabilitas Kelas

Probabilitas kelas adalah frekuensi dari jumlah data yang termasuk pada suatu kelas dibagi oleh jumlah data keseluruhan. Misalnya, pada klasifikasi biner probabilitas dari data yang termasuk ke dalam kelas 1 akan dihitung sebagai:

![Rumus 6](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/6.png)

Pada kasus sederhana tiap kelas akan memiliki probabilitas dari 0.5 atau 50% untuk klasifikasi biner dengan jumlah data yang sama pada tiap kelas.

## Referensi

[Standard Deviation and Variance](https://www.mathsisfun.com/data/standard-deviation.html)

[Naive Bayes for Machine Learning](https://machinelearningmastery.com/naive-bayes-for-machine-learning/)

[Video Penjelasan Gaussian Bayes](https://www.youtube.com/watch?v=H3EjCKtlVog)

[Video Penjelasan *Probability Density Function*](https://www.youtube.com/watch?v=Fvi9A_tEmXQ)

[Think Bayes](dsdj.co/think-bayes)
