**Simple Search & Binary Search**

Algoritma bisa di definisikan sebagai sekumpulan instruksi untuk menyelesaikan suatu task atau suatu tugas tertentu. 
Algoritma bisa dibilang sangat populer maka hampir bisa dipastikan implementasi dari algoritma tersebut juga sudah tersedia dalam bahasa pemrogaman yang menjadi favorit dengan menggunakan bahasa pemrogaman Python. Implementasi dari suatu algoritma itu bisa terbilang useless/tidak berguna kalau kita tidak memahami trade-offs nya atau kita tidak bisa membandingnkan plus minus antar algoritma.

**Binary Search**

Disini kita dihadapkan pada studi kasus untuk mencari suatu kata dalam suatu kamus, kata tersebut diawali huruf K langkah yang bisa dilakukan disini adalah kita bisa saja memulai pencarian di halaman pertama di kamus tersebut dimana kita terus membalik setiap halamannya satu persatu mulai dari halaman awal sampai kita menemukan kata yang kita cari, tetapi untuk kasus kita disini kita memahami yang namanya kamus akan menyimpan sekumpulan kata secara terurut dalam urutan alphabet, dan diketahui huruf K itu atau kata yang diawali huruf K tersebut tidak mungkin berada pada bagian awal pada kamus, jadi kemungkinan besar kita akan memulai pencarian di bagian tengah kamus karena diketahui bahwa huruf K itu berada dibagian tengah dari rangkaian huruf alphabet.
Kasus pencarian kata dalam kamus yang sedang kita hadapi ini bisa dikenal sebagai search problem (masalah pencarian), salah satu solusi yang bisa digunakan disini adalah dengan menggunakan Binary Search, Binary search sendiri merupakan suatu Algoritma dimana input an dari algoritma ini adalah suatu list yang terdiri dari sejumlah elemen yang terurut, ketika elemen yang kita caru pada elemen yang terurut maka binary search akan mengembalikan posisi dari kata yang tadi, tetapi kalau kata yang dicari tidak ditemukan maka binary research akan mengembalikan nilai null (kosong).

**Kasus Pencarian yang Lebih Sederhana**

**Contoh**
 - Semisal memikirkan suatu angka antara 1-100
 - Dan mencoba untuk menebak angka didalam pikiran dengan jumlah tebakan  
   se-sedikit mungkin
 - Untuk setiap tebakan yang diberikan akan diberitahu apakah tebakan 
   tadi terlalu kecil,terlalu tinggi atau tepat.

**Simple Search Way**

Semisal menebak seperti ini : 1,2,3,4 dst.
Semisal menebak angka 1 lalu disini angkanya terlalu rendah maka akan dijawab Too Low, dan disini masih ada kemungkinan angka 99 angka yang lain, lalu akan menjawab angka 2 dan disini akan kembali menjawab Too Low, disini kita sudah mengeliminasi 2 kemungkinan angka dan masih tersisa 98 kemungkinan angka dan proses ini akan secara berlangsung secara sekuensial mulai dari angka yang paling kecil hingga angka yang dicari itu memang ditemukan 
Algoritma semacam ini biasa dikenal Simple Search 

**A Better Way to Search(Binary Search)**

Disini kita akan melihat cara yang lebih baik untuk memecahkan permasalahan yang sama yaitu dengan menggunakan Binary Search  
Disini kita akan memulai dari angka 50 dimana angka 50 adalah nilai tengahnya karena total jangkauannya dari 1-100 kita pilih yang tengahnya yaitu 50, ketika kita menebak angka 50 dan tebakannya disebut Too Low maka kita sudah mengeliminasi sebanyak 50 angka,berikutnya menebak angka 75 dan responnya To High,dengan menggunakan Binary Search kita selalu menebak angka di posisi tengah dan selalu mengeliminasi setengah dari jumlah angka yang tersisa setiap kali kita melakukan tebakan,angka berikutnya adalah 63 karena 63 merupakan nilai tengah antara 50 dan 75,63 Too High dan terus sampe kita menebak angka 57 dan akhirnya ketemu. 

**Binary Search Performance Explained**

Karena jumlah angkanya total ada 100 maka pada tebakan pertama kita sudah mengeliminasi 50 angka,tebakan kedua mengeliminasi 25 angka,tebakan selanjutnya 13 angka,7 angka,2 angka,hingga tebakan terakhir menemukan hasilnya yaitu 1 angka,karena jumlah itemnya total ada 100 maka jumlah tebakan maksimum atau jumlah tebakan terburuk bisa kita lakukan 7 tebakan/7 tahapan.
Disini kita dihadapkan pada suatu kasus mencari 240,000 kata dalam kamus,pertanyaannya adalah untuk kondisi terburuk berapa banyak tahapan yang perlu dilakukan ketika kita menggunakan Simple Search dan ketika kita menggunakan Binary Search. Ketika kita menggunakan Simple Search maka jumlah tahapan terbanyak yang mungkin kita lakukan adalah 240,000 tahapan,bila menggunakan Binary Search hanya menggunakan 18 steps saja, karena setiap kali tebakan Binary Search sudah mengeliminasi sejumlah setengah total jumlah kata yang tersedia dalam kamusnya.Bahwa secara umum untuk elemen sejumlah _n_ kalau kita menggunakan Binary Search maka akan membutuhkan _log2 n_ tahapan dan ini merupakan kondisi terburuknya,sedangkan kalau kita menggunakan Simple Search kita membutuhkan _n_ tahapan kondisi terburuknya. 

**Logarithms**

Logarithms merupakan kebalikan dari pemangkatan atau exponentials
Ketika membahas Big O notation yang ditemui ekspresi log maka selalu mengacu pada log2 
Ketika kita melakukan pencarian elemen Simple Search maka pada kondisi terburuk kita harus melakukan pengecekan pada setiap elemen, dengan kata ketika mempunyai 8 elemen maka kita harus mengecek 8 kali untuk kondisi terburuknya,sedangkan kalau menggunakan Binary Search kondisi terburuk kita hanya cukup melakukan pencarian sebanyak _log n_ kali. 

**Binary Search in Python**

Disini kita akan mencoba mengimplementasikan write binary search dengan menggunakan bahasa python dimana kita akan menampung sekumpulan nilai dalam suatu array.
Disini menjelaskan konsep terkait indexing,yang pertama memiliki index 0,sisi kedua memiliki index 1 dst. Disini terdapat suatu fungsi dengan nama binary search fungsi ini akan menerima 2 parameter,parameter pertama ini akan berupa sorted array atau lebih tepatnya sorted list atau list yang sudah terurut,parameter ke 2 ini akan berisi item yang akan dicari dan bilamana item nya terdapat dalam list tadi maka fungsi ini akan mengembalikan posisi dari item tersebut didalam list nya.Untuk setiap tahapan pencarian akan memantau posisi dari array nya.            



   
  
  
   

  

    





