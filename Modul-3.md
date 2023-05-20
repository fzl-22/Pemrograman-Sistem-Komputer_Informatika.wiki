# Modul III
# Gerbang Logika Kombinasi

Tujuan: 
1.	Mengetahui Apa Gerbang Logika Kombinasi
2.	Memahami Kaitan Aljabar Boolean dengan Logika Kombinasi

Penjelasan:

•	Rangkaian Logika Kombinasi
Rangkaian logika kombinasi merupakan kumpulan dari beberapa gerbang logika yang disusun dengan tingkat kerumitan tertentu. Rangkaian logika kombinasi dapat disederhanakan menjadi rangkaian yang lebih sederhana sehingga dapat menghemat penggunaan komponen untuk perakitan. 
•	Aljabar Boolean
Boolean Algebra adalah matematika yang digunakan untuk menganalisis dan menyederhanakan Gerbang Logika pada Rangkaian-rangkaian Digital Elektronika. Boolean pada dasarnya merupakan Tipe data yang hanya terdiri dari dua nilai yaitu “True” dan “False” atau “Tinggi” dan “Rendah” yang biasanya dilambangkan dengan angka “1” dan “0” pada Gerbang Logika ataupun bahasa pemrograman komputer. Aljabar Boolean ini pertama kali diperkenalkan oleh seorang Matematikawan yang berasal dari Inggris pada tahun 1854. Nama Boolean sendiri diambil dari nama penemunya yaitu George Boole.Dengan menggunakan Hukum Aljabar Boolean ini, kita dapat mengurangi dan menyederhanakan Ekspresi Boolean yang kompleks sehingga dapat mengurangi jumlah Gerbang Logika yang diperlukan dalam sebuah rangkaian Digital Elektronika. 
Berikut adalah hukum-hukum pada aljabar boolean: 

a)  Hukum Komutatif 
1.	X.Y = Y.X 
2.	X+Y = Y+X 

b)  Hukum Asosiatif 

3.	X.(Y . Z) = (X.Y).Z 
4.	X+(Y+Z) = (X+Y)+Z 

c)  Hukum Distributif

5.	X (Y+Z) = XY + XZ 
6.	X+(Y.Z) =( X+Y)(X+Z) 

d)  Hukum AND 

7.	X.0 = 0 
8.	X.1 = X 
9.	X.X=X 

e)  Hukum OR 

10.	X+0 = X 
11.	X+1 = 1 
12.	X+X = X 

f)  Hukum Absorpsi 

13.	X + XY = X 
14.	X (X+Y) = X 
15.	(X+ Y') Y = XY 
16.	XY' + Y = X + Y 
17.	XY + Y' = X + Y 
18.	X+ Y + Z = (X + Y) + Z = X + (Y + Z) 
19.	XYZ = (XY)Z = X(YZ) 
20.	XY+XZ=X(Y+Z) 
21.	(X+Y)(X+Z)=X+YZ 
22.	(X + Y)(Y + Z)(Z + X') = (X + Y)(Z + X') 
23.	XY+YZ+ZX'=XY+ZX' 
24.	(X + Y)(X' + Z) = XZ + X'Y 

g) Hukum de Morgan

1.	(X + Y + Z + . . . )’ = X'Y'Z' . . . 
2.	(XYZ)' = X' + Y' + Z' 


Penyederhaan Fungsi Boolean

•	Penyederhanaan Secara Matematis

Elemenidentitas

x + 0 = x
x . 1 = x


Komplemen

x + x’ = 1
x . x’ = 0

Tertutup

x + x = x
x . x = x 


x + 1 = 1
x . 0 = 0

Involusi

(x’)’ = x


Komutatif

x + y = y + x
xy = yx

Asosiatif

x + (y + z) = (x + y) + z
x(yz) = (xy)z

Distributif

x (y + z) = xy+ xz
x + (yz) = (x + y) (x + z)

DeMorgan

(x + y)’ = x’y’
(xy)’ = x’ + y’

Absorpsi

x + xy= x
x (x + y) = x

•	Penyederhanaan Secara Sederhana

Contoh:	

F1 = (A’+B)A 
= AA’ + AB
= 0 + AB 
= AB

F2 = (A+B’)(A+B)
= AA + AB + AB’ + BB’
= A + AB + AB’ + 0 
= A(1 + B + B’)
= A(1)
= A

•	Penyederhanaan Karnaugh Map 

Peta Karnaugh adalah sebuah metode untuk menyederhanakan sebuah fungsi persamaan logika yang sebenarnya dapat disederhanakan menggunakan aljabar boole. Tetapi penyederhanaan fungsi persamaan logika dengan aljabar boole bergantung pada kemahiran seseorang dalam menurunkan persamaan aljabar sehingga hasil penyederhanaan tidak dapat langsung dipastikan bahwa hasil yang didapatkan adalah hasil yang paling sederhana. Peta karnaugh pun dapat digunakan untuk mencari fungsi persamaan logika dari sebuah tabel kebenaran. Terkadang, kita memiliki sebuah tabel kebenaran (yang diperoleh dari pengumpulan kasus atau kejadian) tetapi belum memiliki persamaan logikanya sehingga sulit membuat untai rangkaian logikanya.
Peta Karnaugh menggambarkan harga/keadaan suatu fungsi untuk setiap kombinasi masukan yang mungkin dibentuk. Jadi sebenarnya, peta Karnaugh memetakan tabel kebenaran dalam kotak-kotak segi empat yang jumlahnya tergantung dari jumlah peubah (variabel) masukan. Pada bagian ini penulis hanya akan menjelaskan peta karnaugh untuk 3 peubah. Karena kasus yang diselesaikan adalah tabel kebenaran dengan 3 peubah.

•	Peta Karnaugh untuk 3 Peubah 

Untuk 3 peubah dapat dibentuk 23 = 8 macam kombinasi. Ini berarti bahwa untuk memetakan harga fungsi dengan tiga peubah dalam peta Karnaugh dibutuhkan 8 kotak. Peta karnaugh 3 peubah dapat dilihat pada gambar 1. 

Suku-suku m diisi dengan nilai 1 jika keluaran yang dihasilkan kombinasi masukan bernilai 1 sedangkan jika keluaran bernilai 0 dibiarkan kosong. Contoh, tinjau tabel kebenaran suatu rangkaian berikut:


A	B	C	X
0	0	0	0
0	0	1	0
0	1	0	0
0	1	1	0
1	0	0	1
1	0	1	1
1	1	0	1
1	1	1	1

Maka peta karnaugh dari tabel kebenarannya adalah

AB
C	00	01	11	10
0			1	1
1			1	1

Perhatikan suku-suku yang dibulatkan. Suku-suku ini disebut daerah minterm. Daerah minterm adalah sebuah daerah di dalam peta karnaugh yang berisi nilai 1 yang bertetangga. Dari minterm tersebut dapat ditentukan nilai keluaran X = A. 

2.1	Pembahasan

Bagaimana penyelesaian rangkaian dari tabel  dibawah  hingga skematik rangkaian yang dibuat. 

Tabel kebeneran rangkaian:

A	B	C	X	Y
0	0	0	0	0
0	0	1	0	1
0	1	0	0	1
0	1	1	1	0
1	0	0	0	1
1	0	1	1	0
1	1	0	1	0
1	1	1	1	1

Digunakan peta karnaugh untuk menentukan persamaan aljabar boole dari tabel, peta karnaughnya sebagai berikut.
Untuk keluaran X dengan masukan A, B, dan C:

AB
C	00	01	11	10
0			1	
1		1	1	1


Dari peta karnaugh di atas maka didapatkan persamaan aljabar boole.
X = C (A’B + AB + AB’) + AB
X = C(A⊕ B)+ AB (C+1) 
 X = C (A⊕ B)+ AB
Dengan persamaan aljabar boole di atas maka didapatkan rangkaian gerbang logika seperti pada gambar 2.
 




 


Untuk keluaran Y dengan masukkan A, B, dan C:

AB
C	00	01	11	10
0		1		1
1	1		1	


Dari peta karnaugh di atas maka didapatkan persamaan aljabar boole.
 
Dengan persamaan aljabar boole di atas didapatkan rangkaian gerbang logika seperti gambar 3.


 



Untuk mendapatkan suatu rangkaian dengan 3 buah masukkan A, B, C dan 2 keluaran X, Y dilakukan sedikit modifikasi berdasarkan gambar 1 dan gambar 2 sehingga didapatkan skematik rangkaian gerbang logika seperti gambar 4.



Berdasarkan skematik rangkaian pada gerbang 3 maka diketahui komponen- komponen elektronika yang dibutuhkan untuk membuat rangkaian gerbang logika dengan tabel kebenaran seperti Tabel 1.

•	Penyederhanaan  POS atau SOP 
Bentuk Kanonik merupakan Fungsi Boolean yang diekspresikan dalam bentuk SOP (Sum of Product) atau POS (Product of Sum) dengan minterm/maxterm. Kanonik memiliki literal yang lengkap. Sedangkan bentuk baku merupakan Fungsi Boolean yang diekspresikan dalam bentuk SOP atau POS dengan minterm atau maxterm mempunyai literal yang tidak lengkap.  Untuk dalam memahami secara lengkap SOP (Sum of Product) diistilahkan dengan jumlah dari hasil perkalian. POS (Product of Sum) diistilahkan dengan perkalian dari hasil penjumlahan.
Untuk dapat memperoleh ekspresi Boolean yang harus diperhatikan hanyalah “output = 1”.  Suku-suku bentuk SOP disebut minterm. sedangkan Untuk mendapatkan mendapatkan bentuk POS (maxterm) diperhatikan hanyalah “keluaran bernilai 0”.
TABEL BOOLEAN BENTUK IKONIK DAN BAKU
Tabel kebenaran adalah tabel yang memuat semua kemungkinan atau kombinasi masukan serta keluaran dari kombinasi tersebut. pada umumnya tabel kebenaran yang memiliki nilai “n” masukan mempunyai “2n”. untuk dapat memahami table tersebut, berikut table kebenaran :
Contoh 1 :
Membuat ekspresi Boolean dalam bentuk SOP dan POS dari tabel kebenaran ini :
 
Penyelesaian :
a. Dalam bentuk SOP, maka yang dilihat adalah Y = 1
 
b. Dalam bentuk POS, maka yang dilihat adalah Y = 0
 
Contoh 2 :
Dalam suatu BANK terdapat beberapa Brangkas yang berisi uang, emas, dan dokumen-dokumen penting lainnya. dalam BANK tersebut terdapat beberapa direktur dan direktu. untuk dapat membuka brangkas tersebut minimal 2 orang baik direksi maupun direktur untuk dapat membuka bangkas tearsebut.   Dalam kasus tersebut, buatlah rangkaian logika sederhana agar case tersebut bisa berjalan :
Penyelesaian :
Dari soal menunjukkan bahwa lemari akan terbuka jika minimal 2 orang dari 3 orang yang ada (dapat menggunakan SOP).a) Masukan (nilai “0” berarti tidak ada orang sedang nilai “1” berarti ada orang).b) Keluaran (nilai “0” berarti pintu tertutup sedang nilai “1” berarti pintu terbuka).
Tabel Kebenarannya :
 
Gambar rangkaian logikanya:
 
BENTUK KANONIK
Beberapa bentuk kanonik fungsi Boolean 3 masukan variabel:
 
Contoh :
Nyatakan fungsi Boolean Y (x, y, z) = ( x + y¯ ) . ( y¯ + z ) dalam bentuk kanonik SOP dan POS.?
Penyelesaian
a) Diambil suku ( x + y¯ ) yang artinya jika nilai masukan 0 1 –, maka Y = 0 (POS)
 
b) Diambil suku ( y‾ + z ) yang artinya jika nilai masukan – 1 0, maka Y = 0 (POS)
 
KONVERSI ANTAR BENTUK KANONIK
Apabila f ( x, y, z ) = f´ ( 1, 2, 5, 7 ) dan f ’ adalah fungsi komplemen dari f, maka f ‘ ( x, y, z ) = f´ ( 0, 3, 4, 6 ) = y0 + y3 + y4 + y6. Dengan menggunakan hukum De Morgan, maka diperoleh fungsi f dalam bentuk POS sebagai berikut:
 
BENTUK BAKU
Beberapa bentuk baku fungsi Boolean 3 variabel:
 
•	Keadaan don’t care
Keadaan don’t care adalah kondisi nilai peubah yang tidak diperhitungkan oleh fungsinya. 
 Artinya nilai 1 atau 0 dari peubah don’t care tidak berpengaruh pada hasil fungsi tersebut.
Contoh: 
	- peraga digital angka desimal 0 sampai 9. 
	- Jumlah bit yang diperlukan untuk merepresentasikan =  4 bit.
	- Bit-bit untuk angka 10-15 tidak terpakai 

•	Dalam menyederhanakan Peta Karnaugh yang mengandung keadaan don’t care, ada dua hal penting sebagai  pegangan. 
•	Pertama, kita anggap semua nilai don’t care (X) sama dengan 1 dan kemudian membentuk kelompok sebesar mungkin yang melibatkan angka 1 termasuk tanda X tersebut. 
•	Kedua, semua nilai X yang tidak termasuk dalam kelompok tersebut kita anggap bernilai 0. 
•	Dengan cara ini, keadaan-keadaan X telah dimanfaatkan semaksimal mungkin, dan kita boleh melakukannya secara bebas.

Contoh:  Sebuah fungsi Boolean, f,  dinyatakan dengan tabel  berikut. Minimisasi fungsi f 
sesederhana mungkin.






Contoh: Minimisasi fungsi Boolean berikut ( dalam bentuk baku SOP dan bentuk baku POS):  f(w, x, y, z) =  (1, 3, 7, 11, 15)
 dengan kondisi don’t care adalah d(w, x, y, z) =  (0, 2, 5).
Penyelesaian:

TUGAS :

1.	Kombinasi 3 gerbang








Rangkaian di atas merupakan kombinasi antara gerbang NOR, AND dan OR. Sehingga dapat dinyatakan seperti dibawah:
D = A NOR B
E = B AND C
F = D NOR E = (A NOR B) NOR (B AND C)

Kerjakan Tabel Kebenaran dibawah dengan 3 Inputan

Input	Output
A	B	C	D = A NOR B	E = B AND C	Y = A XNOR B
0	0	0			
0	0	1			
0	1	0			
0	1	1			
1	0	0			
1	0	1			
1	1	0			
1	1	1			

a.	Nyatakan  Persamaan kombinasi pada rangkaian diatas dengan aljabar boolean
b.	Sederhakan dengan cara  sederhana

2.	Dari table kebenaran dibawah 
a.	Carilah hasil gerbang OR dan AND, setelah hasil diperoleh maka 
b.	gunakan peta karnaugh untuk menentukan persamaan aljabar boole dari tabel, peta karnaughnya. Kemudian 
c.	Membuat ekspresi Boolean dalam bentuk SOP dan POS dari tabel kebenaran ini 
d.	Cek apakah termasuk kondisi don’t care atau tidak?


A	B	C	X
0	0	0	
0	0	1	
0	1	0	
0	1	1	
1	0	0	
1	0	1	
1	1	0	
1	1	1	

