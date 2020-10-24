# Data Cleaning
## Overview
Data Cleaning merupakan teknik membersihkan data dari hal-hal yang tidak diinginkan. Tidak ada yang sempurna di dunia ini, termasuk data. Kenapa data perlu dibersihkan? bisa jadi karena salah, tidak lengkap, tidak penting atau bahkan duplikat.
## Impute Missing Value
1. **Mean** -> Mengisi data yang kosong menggunakan rata-rata<br>
![image](https://user-images.githubusercontent.com/55347970/97087130-e714e380-1651-11eb-97e7-7a760982f6d9.png)<br>
2. **Mode** -> Mengisi data yang kosong menggunakan nilai yang paling sering muncul(modus)<br>
![image](https://user-images.githubusercontent.com/55347970/97087153-090e6600-1652-11eb-9a86-e7a4f94031bb.png)
## Outliers
**Outlier** adalah data yang sangat jauh/berbeda dari data-data lainnya. Beberapa cara untuk mendeteksi outlier :
1. `Q1 - 3/2(Q3-Q1)` untuk outlier bawah
2. `Q3 + 3/2(Q3-Q1)` untuk outlier atas
3. Z-scores
4. Boxplot & Histogram

# Data Transformation
## Overview
Data Transformation adalah proses mengubah data kedalam format yang cocok untuk digunakan, dalam kasus ini untuk data mining. Sebuah data ditransform karean data tersebut bisa berasal dari banyak sumber dengan satuan dan range yang berbeda-beda.
## Technique
1. **Smoothing** -> Teknik yang digunakan untuk mengatasi noise dalam data. Beberapa metode yang digunakan dalam smooting : Binning, Regresion dan Clustering.
2. **Aggregation** -> Summary atau ringkasan dari gabungan beberapa data. Aggregation dapat meggunakan sum, mean, min, max. Contoh : data penjualan haruan digabung menjadi jumlah perbulan
3. **Discretization** -> Mengubah data kontinu menjadi kategorik. Contoh : pengkategorian data usia menjadi kategori [Anak-anak, Remaja, Dewasa]
4. **Generalization** -> Menggeneralisasi low level data menjadi high level data. Contoh : nama daerah digeneralisasi menjadi nama kota [Keputih -> Surabaya , Pasar Rebo -> Jakarta Timur]
5. **Categorical Encoding** -> Representasi data kategorik menjadi numerik
<br>a. One Hot Encoding : satu nilai jadi satu fitur, contoh : [WIB, WIB, WIT, WITA, WIT]<br>
![image](https://user-images.githubusercontent.com/55347970/97087733-63a9c100-1656-11eb-9185-df5b8e7c5952.png)
<br>b. Binary encoding : satu nilai diberi indeks kemudian dibuat representasi binernya, contoh : [Banten: 1, DKI Jakarta: 2, DI Yogyakarta: 3, Jawa Barat: 4, Jawa Tengah: 5, Jawa Timur: 6]<br>![image](https://user-images.githubusercontent.com/55347970/97087918-addf7200-1657-11eb-957a-61ab012e645c.png)
6. **Attribute Construction** -> Pembentukan atribut atau fitur baru. Contoh : Terdapat data `panjang` dan `lebar`, kemudian membuat kolom baru yaitu luas yang diisi dengan nilai `panjang x lebar`.
7. **Normalization** -> Mengubah data numerik ke dalam range tertentu. Beberapa metode yang sering digunakan dalam normalization
<br> a. Min Max Scaling -> Berdasar nilai minimum dan maksimum dari data
<br> b. Decimal Scaling -> Berdasar jumlah digit data terbesar
<br> c. Z-score normalization -> Berdasar rata-rata dan standar deviasi

# Data Reduction
## Overview
Data reduction adalah kegiatan mengurangi ukuran data set tetapi tetap menghasilkan hasil analitis yang sama/hampir sama. Hal ini dilakukan untuk meningkatkan efisiensi dan mengurangi biaya penyimpanan analisis data. Keputusan untuk melakukan data reduction dilakukan ketika dimensi data tinggi sehingga kita perlu menurunkan dimensinya agar lebih mudah dianalisis.
## Technique
1. **Dimensionality reduction** -> Mekanisme pengkodean digunakan untuk mengurangi ukuran kumpulan data
<br> a. Seleksi fitur -> Memilih fitur yang relevan dan menghapus yang lainnya
<br> b. Wavelet Transform -> Data ditransformasikan ke jarak relatif antara obyek pada berbagai tingkat resolusi
<br> c. Prncipal Component Analysis -> Mencari proyeksi yang merekam variasi terbesar dari data
2. **Numerosity reduction** -> Mengurangi volume data dengan memilih alternatif, bentuk kecil dari representasi data
<br> a. Parametric -> Asumsikan data fit model, estimasikan model parameter, store hanya parameter dan discard data, contoh : Model regresi dan Log Linear
<br> b. Non-parametric -> Jangan asumsikan model, contoh ; histogram, clustering dan sampling
# Data Splitting
## Overview
Data Splitting adalah kegiatan membagi dataset menjadi beberapa bagian untuk melakukan pengujian model yang kita punya. Data splitting dilakukan untuk menghindari overfitting pada model dan menghilangkan bias yang menyebabkan model tidak dapat menggeneralisir dengan baik. Biasanya dataset akan dibagi menjadi tiga bagian :
* Training set -> bagian terbesar dari splitting, digunakan untuk melatih(train) model.
* Validation set -> bagian dari training set, digunakan untuk meeminimalisir error model.
* Test set -> bagian sisa dari dataset, digunakan untuk mengevaluasi model.
## Technique
1. **Manual** -> Membagi data dengan mengedit secara langsung data yang kita punya dengan rasio yang diinginkan
2. **Train Test Split** -> Membagi data secara random menjadi dua bagian<br>
![image](https://user-images.githubusercontent.com/55347970/97088989-d323ae80-165e-11eb-8385-67bb00680690.png)
<br> 3. **KFold** -> Membagi data menjadi train test sebanyak K Fold dengan elemen bergantian<br>
![image](https://user-images.githubusercontent.com/55347970/97089074-7e346800-165f-11eb-8649-c84a95dec307.png)
<br> 4. **Shuffle Split** -> Membagi data menjadi train test sebanyak N<br>
![image](https://user-images.githubusercontent.com/55347970/97089254-c3a56500-1660-11eb-9ba7-a046aa084b54.png)

### [link to presentation](https://docs.google.com/presentation/d/14pxfP80gfW1-sXWMlUwRpPWZzqjwUWRfzesEGSnxTpg/edit?usp=sharing)