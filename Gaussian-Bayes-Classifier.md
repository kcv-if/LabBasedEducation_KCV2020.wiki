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

## Pembelajaran Gaussian Naive Bayes

Sederhananya kita hanya menghitung rataan dan deviasi standar seperti pada rumus sebelumnya.

![Rumus 11](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/11.png)

![Rumus 12](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/12.png)

Dimana:

* x merupakan nilai masukan
* n adalah jumlah total data
* xi adalah nilai spesifik dari variabel x untuk data ke-i

## Melakukan Prediksi dengan Model Gaussian Naive Bayes

Probabilitas dari nilai x dihitung dengan _Gaussian Probability Density Function (PDF)_. _PDF_ sendiri merupakan sebuah fungsi. Untuk setiap nilai yang dimasukkan ke fungsi ini akan menghitung probabilitas densitas. Namun yang perlu diingat __densitas__ bukanlah __probabilitas__. Densitas dapat berisikan __nilai 0__ dan __nilai positif apapun__, tidak terikat seperti probabilitas yang hanya dari __0 hingga 1__. Jika kamu mengintegralkan densitas pada jangkauan kontinyu maka hasilnya merupakan probabilitas.  Untuk penjelasan lebih lanjut mengenai _PDF_ kalian bisa menonton video [disini](https://www.youtube.com/watch?v=Fvi9A_tEmXQ "Penjelasan oleh Khan Academy").

Ketika membuat prediksi, parameter-parameter dibawah dimasukkan ke _GPDF_ dengan nilai masukan baru untuk sebuah variabel dan akan menyajikan estimasi probabilitas dari nilai masukan baru untuk sebuah kelas:

![Rumus 13](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/13.png)

Dimana:

* pdf adalah _Gaussian PDF_
* mean adalah rataan data (dilambangkan _miu_)
* sd adalah nilai deviasi standar data (dilambangkan _tau_ / _sigma_)
* x merupakan nilai masukan
* _phi_ dan _e_ merupakan konstanta

Kita dapat memasukkan probabilitas ini ke persamaan seperti pada Naive Bayes sebelumnya dengan nilai riil atau kontinyu. Misalnya, mengadaptasi perhitungan sebelumnya untuk nilai `weather` dan `car`:

![Rumus 14](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/14.png)

## Tambahan

Untuk gambaran umum yang lebih jelas, kami sarankan tonton video berikut dengan kecepatan 1.5 🏃‍♂️🏃‍♀️

[![Watch this on 1.5 speed!](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/g_naive_bayes_video.png)](https://www.youtube.com/watch?v=H3EjCKtlVog "Watch this on 1.5 speed!")

Pada Orange Data Mining sejauh yang kami eksplorasi tak ada Gaussian Naive Bayes. Namun, kalian bisa mengeksplorasinya di bahasa pemrograman seperti `Python` yang telah mengakomodasinya dalam library `scikit-learn`.

## Referensi

[Standard Deviation and Variance](https://www.mathsisfun.com/data/standard-deviation.html)

[Naive Bayes for Machine Learning](https://machinelearningmastery.com/naive-bayes-for-machine-learning/)

[Video Penjelasan Gaussian Bayes](https://www.youtube.com/watch?v=H3EjCKtlVog)

[Video Penjelasan *Probability Density Function*](https://www.youtube.com/watch?v=Fvi9A_tEmXQ)

[Think Bayes](dsdj.co/think-bayes)
