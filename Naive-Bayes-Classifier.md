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

Kita dapat drop ****

## Referensi

[Naive Bayes for Machine Learning](https://machinelearningmastery.com/naive-bayes-for-machine-learning/)