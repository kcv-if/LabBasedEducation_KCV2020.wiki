# Nearest Neighbor Classifier (K-NN)

## Pendahuluan
Algoritma **K-nearest neighbor** adalah sebuah metode untuk melakukan klasifikasi terhadap objek berdasarkan data pembelajaran yang jaraknya paling dekat dengan objek tersebut. **K-nearest neighbors** melakukan klasifikasi dengan proyeksi data pembelajaran pada ruang berdimensi banyak. Ruang ini dibagi menjadi bagian-bagian yang merepresentasikan kriteria data pembelajaran. Setiap data pembelajaran direpresentasikan menjadi titik-titik c pada ruang dimensi banyak.

![](https://user-images.githubusercontent.com/47777354/98324720-99b84f00-201f-11eb-9378-0cd88a9be22a.JPG)

K-NN dari x adalah titik data yang memiliki jarak k **terkecil** ke x.

## Step- Step K-NN
1. Membuka Data
2. Menghitung Jarak Antara 2 Titik

   a. **Euclidean Distance**

      Jarak Euclidean adalah formula untuk mencari jarak antara 2 titik dalam ruang dua dimensi.

      <img src="https://user-images.githubusercontent.com/47777354/98324911-22cf8600-2020-11eb-8296-bb3691da14c0.png " width="300" height="100" />

   b. **Hamming Distance**

      Jarak Hamming adalah cara mencari jarak antar 2 titik yang dihitung dengan panjang vektor biner yang dibentuk oleh dua titik tersebut dalam block kode biner.

   c. **Manhattan Distance**

      Manhattan Distance atau Taxicab Geometri adalah formula untuk mencari jarak d antar 2 vektor p,q pada ruang dimensi n.

   d. **Minkowski Distance**

      Minkowski distance adalah formula pengukuran antar 2 titik pada ruang vektor normal yang merupakan hibridisasi yang mengeneralisasi euclidean distance dan mahattan distance.

3. Menentukan Neighbor

4. Menetapkan Akurasi

# Referensi

[Pengenalan KNN](https://www.advernesia.com/blog/data-science/pengertian-dan-cara-kerja-algoritma-k-nearest-neighbours-knn/)

[KNN Pada Orange](https://orange3.readthedocs.io/projects/orange-visual-programming/en/latest/widgets/model/knn.html)

[Video Tutorial](https://youtu.be/t1UiBaoJyK4)