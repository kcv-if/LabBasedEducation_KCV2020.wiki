# Support Vector Machine Classifier

# Konsep

Secara teori dasar, SVM merupakan algoritma yang melakukan pembagian data oleh garis atau bidang yang disebut *hyperplane*. Garis atau bidang *hyperplane* dapat berdimensi 0 sampai tak hingga sehingga algoritma ini sangat cocok untuk data multidimensional. Titik data yang menjadikan batas dari *hyperplane* disebut *support vector*.  Jarak antara kelas-kelas yang dipisahkan oleh *hyperplane* dinamakan *soft margin*. Tujuan dari algoritma SVM adalah mencari *maximal margin* yang ditentukan dari *support vector* yang ada.

![Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/Untitled.png](Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/Untitled.png)

*Hyperplane* memisahkan dua kelas secara linear. Titik-titik yang dilingkari merupakan *support vector* dari masing-masing kelas.

Teknik dasar yang menciptakan SVM adalah maximal margin classifier. Maximal margin classifier membagi data dengan mencari jarak maksimal dengan support vector tiap kelas training data. Kurang lebih pengertian dan konsep dari maximal margin classifier sama dengan SVM linear kernel.

## Linear Kernel

Secara gambaran, linear kernel memisahkan kelas dengan *hyperplane* dua dimensi atau garis lurus. Persamaan kernelnya adalah 

![Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/linear_kernel_eq.png](Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/linear_kernel_eq.png)

Penggunaan pada *sklearn*, dapat menggunakan [LinearSVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.LinearSVC.html#sklearn.svm.LinearSVC) atau [SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC). Jika menggunakan LinearSVC, maka persamaan umumnya (dapat dilihat pada referensi sklearn):

![Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/linear_kernel_eq_2.png](Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/linear_kernel_eq_2.png)

_l_ adalah banyaknya *support vector*, _C_ adalah hyperparameter regularisasi, $w$ adalah vektor bobot (*weight*) yang didapatkan dari *support vector v*, phi(xi) adalah [Euler's totient function](https://en.wikipedia.org/wiki/Euler%27s_totient_function#:~:text=In%20number%20theory%2C%20Euler's%20totient,be%20called%20Euler's%20phi%20function.&text=For%20example%2C%20the%20totatives%20of,%2C%205%2C%207%20and%208.) dari $x_i$. Penggunaan LinearSVC tidak dapat dibuah kernelnya karena tidak menggunakan dualitas yang menghitung *[inner product](https://en.wikipedia.org/wiki/Inner_product_space)* linear antar data training. Juga dengan LinearSVC mengaplikasikan *loss function [Hinge Loss](https://en.wikipedia.org/wiki/Hinge_loss)*. Untuk penjelasan lebih dalam, dapat dilihat disumber referensi bawah.

# Hyperparameter

❄ SVM dapat mengabaikan *[outlier](https://www.notion.so/Outlier-Detection-cbaa314a8ff3492c830da0093b32bcf9)* dengan melakukan *hyperparameter tuning* *C* dan *gamma*. 

## Regularization

Parameter *C* adalah regularisasi yang menentukan seberapa besar *outlier* atau data-data *training* diabaikan (*misclassification*). Semakin besar nilai *C*, maka SVM akan memilih *margin* yang lebih sempit untuk memisahkan kelas-kelas berdasarkan *support vector* yang ada. Kebalikannya, semakin kecil nilai *C*, SVM akan memilih *margin* yang lebih lebar. 

Namun, masalah yang akan terjadi jika memilih nilai *C* terlalu **besar adalah akan terjadi *overfitting*, yaitu *classifier* terlalu memisahkan data-data training dan tidak menggeneralisasi data-data yang belum pernah ada sebelumnya (*test data*).

![Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/Untitled%201.png](Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/Untitled%201.png)

Juga dengan nilai *C* yang terlalu kecil mengakibatkan *underfitting*, yaitu ketidakmampuan *classifier* dalam menggeneralisasi data-data training sehingga model menghasilkan klasifikasi yang salah dan meningkatkan nilai *error* untuk training data dan test data.

## Gamma

Nilai dari *hyperparameter gamma* akan membedakan seberapa besar data yang jauh dari *margin* dapat berperan dalam perhitungan *soft margin* (jarak antar *support vector* tiap kelas). Jika nilai *gamma* kecil, data yang berjauhan dari *margin* awal, akan dihitung untuk optimasi *soft margin*, dan juga nilai *gamma* sebaliknya. Secara penggunaannya, *gamma* akan berguna untuk perhitungan menggunakan kernel RBF yang akan dijelaskan nanti.

## Kernel Trick

Untuk melakukan perhitungan data yang memiliki dimensi besar, SVM dapat menggunakan kernel trick untuk memisahkan kelas-kelas dari data training tersebut. Disebut *kernel trick* karena secara konsepnya, data-data tersebut dilakukan *transformasi* untuk mendapatkan gambaran pada dimensi besar tanpa perlu melakukan transformasi data yang sebenarnya. Terdapat empat kernel yang biasa digunakan, yaitu linear kernel, polynomial kernel, radial based function kernel, dan sigmoid kernel.  Untuk sigmoid kernel, mungkin akan dibahas dalam NN notebook.

### Polynomial Kernel

![Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/poly_kernel_eq.png](Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/poly_kernel_eq.png)

Dengan kernel ini, data akan ditransformasikan sesuai nilai *d* yaitu dimensi, dengan nilai *c* adalah konstan. Degree of freedom *d* akan melakukan transformasi sehingga *hyperplane* dimensi *d-1* dapat terbentuk dan memisahkan kelas-kelas berdasarkan *support vector*. Semakin besar nilai *d* akan menyebabkan *overfitting*. 

Pada *sklearn*, dapat menggunakan [SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC) dengan parameter *`kernel='poly'`*dan *`d=3`* sebagai dimensi default dari *sklearn*.

### Radial Based Function (RBF)

![Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/rbf_kernel_eq.png](Support%20Vector%20Machine%20Classifier%20530bf2695cfc4e7fb19cd2c7048156ea/rbf_kernel_eq.png)

Kernel RBF merupakan kernel default pada [SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC) karena memiliki kemampuan untuk komputasi data dimensi besar tanpa perlu melakukan transformasi data sesungguhnya. Dengan perhitungan kernel RBF, hasil dari perhitungan tersebut merupakan representasi dimensi tingginya. 

Parameter $\gamma$ atau *gamma* merupakan parameter untuk menentukan perhitungan *support vector* dari *margin* *hyperplane-*nya.

# Referensi

[Support Vector Machine Classifier](https://www.notion.so/Support-Vector-Machine-Classifier-40440c1e1dfa449b83b0429d9e67d97a)

[Support Vector Regression](https://www.notion.so/Support-Vector-Regression-440303515fb84560b8b7aad2e5b51291)

[Support Vector Machine (Detailed Explanation)](https://towardsdatascience.com/support-vector-machine-support-vector-classifier-maximal-margin-classifier-22648a38ad9c)

[1.4. Support Vector Machines - scikit-learn 0.23.2 documentation](https://scikit-learn.org/stable/modules/svm.html#svm-mathematical-formulation)

[Support Vector Machine - Introduction to Machine Learning Algorithms](https://towardsdatascience.com/support-vector-machine-introduction-to-machine-learning-algorithms-934a444fca47)

[Support-vector networks](https://link.springer.com/article/10.1007/BF00994018)

[Understanding the Bias-Variance Tradeoff](https://towardsdatascience.com/understanding-the-bias-variance-tradeoff-165e6942b229)

[Understanding the mathematics behind Support Vector Machines](https://shuzhanfan.github.io/2018/05/understanding-mathematics-behind-support-vector-machines/)