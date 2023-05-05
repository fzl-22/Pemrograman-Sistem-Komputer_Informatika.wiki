# 1.Tujuan Praktikum

1. Mengenalkan kaidah-kaidah dan hukum gerbang aljabar Boolean.
2. Mengenalkan tabel kebenaran dari gerbang-gerbang logika. 
3. Mengenalkan gerbang-gerbang logika.
 
# 2. Multisim

Untuk instalasi multisim bisa dilihat di link ini [**installasi multisim**](https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YH77CAG&l=en-ID)

# 3.Gerbang Logika

Gerbang logika adalah proses pengolahan input bilangan biner dengan teori matematika boolean. Seperti yang kita ketahui, bilangan biner sendiri terdiri dari angka 1 dan 0, Sifat - sifat gerbang logika adalah sebagai berikut : 
1. Rangkaian satu atau lebih sinyal masukkan tetapi hanya menghasilkan satu sinyal keluaran.
2. Rangkaian digital dengan dua keadaan karena sinyal masukan atau keluaran hanya berupa tegangan tinggi atau rendah (1 atau 0).
3. Setiap keluarannya tergantung sepenuhnya pada sinyal yang diberikan pada masukan-masukannya.

* Tabel kebenaran

![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Picture1.jpg)

# 4. Cara Menggunakan Multisim

 1. Setelah membuka aplikasi multisim akan terlihat tampilan seperti ini
    ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Screenshot%20(34).png)

 2. Untuk menambahkan gerbang logika baru silahkan cari menu $Place TTL$
 
    ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Screenshot%202023-05-03%200858112.png) 

 3. lalu akan muncul tampilan pemilihan terminal dan componen 
 
    ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Screenshot%20(36).png) 

 4. Untuk list gerbang nya akan di beri dibawah ini : 
   
  * Gerbang AND = 7408J

  * Gerbang OR  = 7432N

  * Gerbang NOT = 7404N

  * Interactive Digital Construct(untuk memberi tinggi/rendah pada gerbang logika) =
 
    ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Screenshot%20(37).png)
  
  * Probe Light = untuk melihat output yang dihasilkan(jika output high maka lampu akan menyala)

    ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Screenshot%20(38).png)

5. lalu hubungkan semua komponen hingga semua tersambung seperti di gambar ini 

   ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Screenshot%20(39).png)

6. Setelah semua tersambung,maka rubah interactive digital construct sesuai tabel kebenaran untuk mendapatkan high/low dan lakukan $RUN$ untuk menjalankan simulasi


# 5. Aljabar Boolean

 Aljabar boolean merupakan aljabar yang berhubungan dengan variabel-variabel biner dan operasi-operasi logik. Variabel-variabel diperlihatkan dengan huruf-huruf alfabet, dan tiga operasi dasar dengan AND, OR dan NOT (komplemen). Fungsi boolean terdiri dari variabel-variabel biner yang menunjukkan fungsi, suatu tanda sama dengan, dan suatu ekspresi aljabar yang dibentuk dengan menggunakan variabel-variabel biner, konstanta-konstanta 0 dan 1, simbol-simbol operasi logik, dan tanda kurung. Aljabar Boolean merupakan bagian dari matematika yang telah banyak dipergunakan dalam rangkaian digital dan komputer. Setiap keluaran dari suatu atau kombinasi beberapa buah gerbang dapat digunakan dalam suatu rangkaian logika yang disebut ungkapan Boolean.

* Notasi Aljabar Boolean

 ![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Picture2.jpg)

# 6.Teorema De Morgan

 Teori ini menyatakan bahwa komplemen dari hasil penjumlahan akan sama dengan hasil perkalian dari masing-masing komplemen. Teori ini melibatkan gerbang NOR dan NAND.

* (A.B)’=A’ + B’
* (A+B)’ = A’. B’

# 7.Karnough-Map (K-MAP)
 Peta Karnaugh atau Karnaugh Map atau K-Map adalah suatu teknik penyederhanaan ekspresi aljabar Boole dengan cara pemetaan.

![](https://github.com/fzl-22/Pemrograman-Sistem-Komputer_Informatika/blob/master/Assets/Picture3.jpg)

## soal modul
Untuk IF-02-03. Tugas ini dikumpulkan pada:
- Tanggal 12 Mei 2023 pukul 13.15 (saat masuk praktikum, tidak ada toleransi keterlambatan)
- Dikerjakan di kertas folio bersama dengan anggota kelompok yang sudah dibentuk sebelumnya.

1. Gambarkan rangkaian gerbang dari fungsi berikut 
 *  Q = ( AB’) + (A’C) + (ABC)
 *  Q = ((AB)’C) (ABC)(A(BC)’)
2. Sederhanakanlah fungsi boolean berikut dengan menggunakan teori dasar aljabar boolean:
 * F = A’B’C’ + A’BC’ + A’B’C + A’BC+AB’C
 * F = X’YZ+ X’Y’Z +X’YZ’+XYZ+XY’Z
3. Buatlah tabel kebenaran dan diagram logika untuk fungsi berikut:
 * F1 = xy + (y (xz’))
 * F2 = (z (xyz’)) + (xz) + (yz)’
4. Sederhanakan Fungsi Aljabar Boolean berikut dengan menggunakan Karnaugh Map:
 * A’(BC+AB. BA’)
 * ((A+B’+C’)’) . ((A’+B+C’)’)





 







