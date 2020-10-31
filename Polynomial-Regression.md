# Polynomial Regression

> Linear Regression membutuhkan hubungan yang linear antara dependent variable dan independent variable. Namun bagaimana jika persebaran data lebih kompleks seperti yang ditunjukkan oleh gambar di bawah? Bisakah model linear digunakan untuk data non-linear? Bagaimana kita dapat membuat sebuah kurva yang terbaik untuk data tesebut?

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/data_poly_example.png)

## Kenapa Polynomial Regression?

Untuk memahami kenapa kita membutuhkan polynomial regression, ayo kita coba terlebih dahulu untuk membuat dataset acak.
```
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
x = 2 - 3 * np.random.normal(0, 1, 20)
y = x - 2 * (x ** 2) + 0.5 * (x ** 3) + np.random.normal(-3, 3, 20)
plt.scatter(x,y, s=10)
plt.show()
```
Data yang dibuat akan terlihat seperti di bawah ini.

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/data_poly.png)

Mari kita coba untuk menerapkan model linear regression pada dataset ini.
```
import numpy as np
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression

np.random.seed(0)
x = 2 - 3 * np.random.normal(0, 1, 20)
y = x - 2 * (x ** 2) + 0.5 * (x ** 3) + np.random.normal(-3, 3, 20)

# transforming the data to include another axis
x = x[:, np.newaxis]
y = y[:, np.newaxis]

model = LinearRegression()
model.fit(x, y)
y_pred = model.predict(x)

plt.scatter(x, y, s=10)
plt.plot(x, y_pred, color='r')
plt.show()
```
Plot dari garis yang paling cocok adalah seperti di bawah ini.

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/linear_regression_plot.png)

Kita dapat melihat bahwa garis lurus tidak sesuai dengan pola dari data. Ini adalah sebuah contoh dari **under-fitting**. Hasil perhitungan dari RMSE dan R<sup>2</sup> dari garis linear meemberikan nilai:
```
RMSE of linear regression is 15.908242501429998.
R2 score of linear regression is 0.6386750054827146
```

> Untuk mengatasi under-fitting, kita perlu untuk menaikkan kompleksitas dari model.

Untuk mengubah ke kompleksitas yang lebih tinggi, kita akan menggunakan Class `PolynomialFeatures` yang disediakan oleh `scikit-learn`. Selanjutnya, kita akan melatih model menggunakan Linear Regression.
```
import operator

import numpy as np
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score
from sklearn.preprocessing import PolynomialFeatures

np.random.seed(0)
x = 2 - 3 * np.random.normal(0, 1, 20)
y = x - 2 * (x ** 2) + 0.5 * (x ** 3) + np.random.normal(-3, 3, 20)

# transforming the data to include another axis
x = x[:, np.newaxis]
y = y[:, np.newaxis]

polynomial_features= PolynomialFeatures(degree=2)
x_poly = polynomial_features.fit_transform(x)

model = LinearRegression()
model.fit(x_poly, y)
y_poly_pred = model.predict(x_poly)

rmse = np.sqrt(mean_squared_error(y,y_poly_pred))
r2 = r2_score(y,y_poly_pred)
print(rmse)
print(r2)

plt.scatter(x, y, s=10)
# sort the values of x before line plot
sort_axis = operator.itemgetter(0)
sorted_zip = sorted(zip(x,y_poly_pred), key=sort_axis)
x, y_poly_pred = zip(*sorted_zip)
plt.plot(x, y_poly_pred, color='m')
plt.show()
```

Hasil fitting dari model linear regression yang ditransformasi dapat diliat dari plot di bawah.

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_deg_2.png)

Kita langsung dapat melihat bahwa kurva quadratic lebih cocok digunakan daripada garis lurus. Hasil perhitungan dari RMSE dan R<sup>2</sup> memberikan nilai berikut:
```
RMSE of polynomial regression is 10.120437473614711.
R2 of polynomial regression is 0.8537647164420812.
```

> Kita dapat melihat bahwa nilai RMSE menurun dan nilai R<sup>2</sup> meningkat dibangdingan dengan garis lurus.

Jika kita mencoba dengan kurva cubic (degree=3), kita dapat melihat kurvanya melewati lebih banyak data point dibandingan dengan garis quadratic dan garis lurus.

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_deg_3.png)

Jika kita lebih lanjut meningkatkan derajatnya ke 20, kita dapat melihat bahwa kurvanya melewati lebih banyak dapat. Berikut adalah perbandingan kurva derajat 3 dan kurva derajat 20.

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_deg_3vs20.png)

Untuk derajat 20, model juga menggunakan noise dari data. Ini adalah contoh dari **over-fitting**. Walaupun model ini melewati paling banyak point data, model ini akan gagal untuk mengeneralisir data yang tidak terlihat.

> Untuk mencegah over-fitting, kita dapat menambahkan lebih banyak data training, sehingga model tidak belajar dengan noise di dalam sistem dan dapat lebih general.

## Penerapan Polynomial Regression
Selanjutnya kita akan mencoba menerapkan penggunaan Polynomial Regression untuk memprediksi gaji seorang calon karyawan. Berikut adalah datasetnya.

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/salary_dataset.jpeg)

Kita coba untuk memplotkan datasetnya menggunakan matplotlib.
```
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
x = np.array([[1],[2],[3],[4],[5],[6],[7],[8],[9],[10]])
y = np.array([[45000],
              [50000],
              [60000],
              [80000],
              [110000],
              [150000],
              [200000],
              [300000],
              [500000],
              [1000000]])
plt.scatter(x,y)
plt.show()
```
![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/dataset_plot.jpeg)

Kalau kita cermati grafik data yang kita miliki tidak berbentuk linear, tetapi mari kita coba implementasikan Simple Linear Regression:

```
from sklearn.linear_model import LinearRegression
lin_reg = LinearRegression()
lin_reg.fit(x,y)

# visualizing
plt.scatter(x,y, color = 'red')
plt.plot(x, lin_reg.predict(x), color = 'blue')
plt.xlabel('Position level')
plt.ylabel('Salary')
plt.show()
```

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/linear_regression.jpeg)

Jika kita lihat grafik di atas, bisa kita cermati bahwa model Simple Linear Regression tidak sesuai dengan dataset yang kita miliki (under-fitting).

Oleh karena itu, kita akan mencoba menggunakan Polynomial Regression pada projek ini.

```
from sklearn.preprocessing import PolynomialFeatures
poly_reg = PolynomialFeatures()
x_poly = poly_reg.fit_transform(x)
poly_reg.fit(x_poly, y)
lin_reg_2 = LinearRegression()
lin_reg_2.fit(x_poly, y)

# visualizing
plt.scatter(x,y, color = 'red')
plt.plot(x, lin_reg_2.predict(x_poly), color = 'blue')
plt.xlabel('Position level')
plt.ylabel('Salary')
plt.show()
```

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_reg_2.jpeg)

Bisa kita lihat dari grafik, bahwa model yang sekarang kita miliki, sudah agak lebih fit dengan data daripada model sebelumnya.

Sekarang kita akan ubah degree dari poly_reg menjadi 3.

```
poly_reg = PolynomialFeatures(degree = 3)
x_poly = poly_reg.fit_transform(x)
poly_reg.fit(x_poly, y)
lin_reg_2 = LinearRegression()
lin_reg_2.fit(x_poly, y)

# visualizing
plt.scatter(x,y, color = 'red')
plt.plot(x, lin_reg_2.predict(x_poly), color = 'blue')
plt.xlabel('Position level')
plt.ylabel('Salary')
plt.show()
```

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_reg_3.jpeg)

Bisa kita cermati bahwa dengan degree = 3, model mendekati data agak lebih baik daripada degree = 2. Kalau kita coba dengan degree = 4, maka hasilnya menjadi lebih mendekati lagi:

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_reg_4.jpeg)

Namun, kita harus cermat dan waspada terhadap kondisi over-fitting.

Sekarang kita mencoba visualisasi model yang kita punya saat ini dengan grafik yang lebih detail (0.1 step):

```
x_grid = np.arange(min(x), max(x), 0.1)
x_grid = x_grid.reshape((len(x_grid), 1))
plt.scatter(x,y, color = 'red')
plt.plot(x_grid, lin_reg_2.predict(poly_reg.fit_transform(x_grid)), color = 'blue')
plt.xlabel('Position level')
plt.ylabel('Salary')
plt.show()
```

Lalu hasil grafiknya menjadi lebih melengkung:

![Gambar](https://github.com/kcv-if/LabBasedEducation_KCV2020/blob/main/poly_reg/poly_reg_4_grid.jpeg)

Lalu proses yang terakhir, memprediksi gaji calon karyawan tersebut di perusahaan sebelumnya.

```
# predicting
lin_reg_2.predict(poly_reg.fit_transform([[6.5]]))
```

Angka 6.5 adalah perkiraan posisi calon karyawan pada data penerimaan gaji di perusahaan sebelumnya. Dimana ia sempat bekerja di posisi 6 (Region Manager) dan posisi 7 (Partner).

Maka kita akan mendapatkan hasil
```
array([[158862.45265155]])
```

sumber:
* https://towardsdatascience.com/polynomial-regression-bbe8b9d97491
* https://medium.com/@adriantoto/memprediksi-gaji-dengan-polynomial-regression-5eb665063da7