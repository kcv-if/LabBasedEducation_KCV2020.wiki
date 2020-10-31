# Naive Bayes Classifier

## Pengantar

Di pembelajaran mesin / *machine learning*, kita sering menyeleksi hipotesis terbaik (h) dari data yang diberikan (d). Pada masalah klasifikasi, hipotesis kita (h) merupakan kelas untuk dimasukkan pada data baru (d). Cara termudah untuk menyeleksi hipotesis paling memungkinkan terhadap data yang diberikan adalah dengan menggunakan pengetahuan awal mengenai masalah tersebut. Teorema Bayes menyediakan cara dengan melakukan perhitungan probabilitas dari hipotesis terhadap pengetahuan awal yang diberikan.

Teoream Bayes dinyatakan sebagai berikut:

![Rumus 1](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/1.png)

Dimana:

* **P(h|d)** adalah probabilitas hipotesis h terhadap data d yang diberikan. Ini juga termasuk **conditional probability**, dimana probabilitas h jika ada d. Ini sering disebut **posterior probability**
* **P(d|h)** adalah probabilitas data d terhadap hipotesis h yang diberikan benar. Ini juga termasuk **conditional probability**, dimana probabilitas d jika ada h
* **P(h)** adalah probabilitas hipotesis h benar terjadi terlepas data yang ada. Ini disebut dengan **prior probability** dari h
* **P(d)** adalah probabilitas data d terlepas apapun hipotesisnya

Setelah melakukan perhitungan *posterior probability* untuk sejumlah hipotesis berbeda, maka kita dapat menyeleksinya dengan probabilitas terbesar. Ini adalah hipotesis termungkin terbesar dan dapat disebut sebagai  hipotesis **maximum a posteriori (MAP)**.

Dapat ditulis sebagai berikut:

![Rumus 2](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/2.png)

atau

![Rumus 3](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/3.png)

atau

![Rumus 4](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/4.png)

Kita dapat melakukan drop pada **P(d)** karena itu merupakan konstan dan digunakan untuk normalisasi saja. Jika kita memiliki jumlah genap pada setiap kelas pada data latih kita, maka probabilitas tiap kelas **P(h)** akan sama atau konstan juga. Oleh karena itu, maka kita dapat drop juga jika kasusnya seperti itu dan berakhir seperti dibawah ini:

![Rumus 5](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/5.png)

## Classifier

Naive Bayes merupakan algoritma klasifikasi untuk klasifikasi biner (2 kelas) dan klasifikasi *multi-class*. Teknik ini mudah dipahami ketika dideskripsikan menggunakan masukan nilai biner atau kategorikal. Mengapa dinamakan *naive* atau *idiot* Bayes karena perhitungan dari probabilitas untuk tiap hipotesis disimplifikasi untuk memudahkan kepraktisan perhitungan. Daripada mencoba menghitung nilai dari tiap atribut **P(d1, d2, ..., dn|h)** sekaligus, mereka berasumsi bersyarat secara independen terhadap nilai target yang diberikan dan dihitung sebagai **P(d1|h) * P(d2|h) * ... * P(dn|h)** dan seterusnya. Ini adalah asumsi yang sangat kuat yang paling tak mungkin dalam data nyata, yaitu bahwa atribut tak berinteraksi. Namun demikian, pendekatan ini bekerja dengan sangat baik pada data dimana asumsi ini tak berlaku.

## Representasi yang Digunakan

Representasi untuk Naive Bayes adalah probabilitas. List dari sejumlah probabilitas meliputi:

* **Class Probabilities**: Probabilitas tiap kelas di data latih
* **Conditional Probabilities**: Probabilitas bersyarat dari tiap nilai masukan terhadap nilai kelas yang diberikan

## Pembelajaran Naive Bayes

Pembelajaran model Naive Bayes dari data latih cepat. Pelatihan cepat karena hanya probabilitas tiap kelas dan probabilitas tiap kelas terhadap nilai masukan yang berbeda yang dihitung. Tak ada koefisien yang perlu disesuaikan untuk prosedur optimasi

### Perhitungan Probabilitas Kelas

Probabilitas kelas adalah frekuensi dari jumlah data yang termasuk pada suatu kelas dibagi oleh jumlah data keseluruhan. Misalnya, pada klasifikasi biner probabilitas dari data yang termasuk ke dalam kelas 1 akan dihitung sebagai:

![Rumus 6](https://github.com/kcv-if/LabBasedEducation_KCV2020/wiki/image/6.png)

Pada kasus sederhana tiap kelas akan memiliki probabilitas dari 0.5 atau 50% untuk klasifikasi biner dengan jumlah data yang sama pada tiap kelas.

## Referensi

[Naive Bayes for Machine Learning](https://machinelearningmastery.com/naive-bayes-for-machine-learning/)

[Video Penjelasan Naive Bayes](https://www.youtube.com/watch?v=O2L2Uv9pdDA)

[Dokumentasi Widget Naive Bayes pada Orange](https://orange.biolab.si/widget-catalog/model/naivebayes/)

[Video Penjelasan Gaussian Bayes](https://www.youtube.com/watch?v=H3EjCKtlVog)
