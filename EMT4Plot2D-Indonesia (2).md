# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan grafik 2D dengan
software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).


## Plot Dasar

Ada fungsi-fungsi plot yang sangat dasar. Ada koordinat layar, yang selalu
berkisar dari 0 sampai 1024 pada setiap sumbu, tidak peduli apakah layarnya
persegi atau bukan. Dan ada koordinat plot, yang dapat diatur dengan setplot().
Pemetaan antara kedua koordinat bergantung pada jendela plot saat ini. Misalnya,
shrinkwindow() bawaan menyisakan ruang untuk label sumbu dan judul plot.


Pada contoh ini, kita hanya menggambar beberapa garis acak dengan berbagai
warna. Untuk rincian fungsi-fungsi ini, pelajari fungsi inti EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/EMT4Plot2D-Indonesia%20(2)-001.png](images/EMT4Plot2D-Indonesia%20(2)-001.png)

\>reset;


Grafik perlu ditahan (hold), karena perintah plot() akan menghapus jendela plot.


Untuk menghapus semua yang telah kita lakukan, kita gunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar plot sebagai inset di dalam plot lain. Ini
dilakukan dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa
jendela ini tidak menyediakan ruang untuk label sumbu di luar jendela plot. Kita
harus menambahkan margin untuk itu sesuai kebutuhan. Perhatikan juga bahwa kita
menyimpan dan memulihkan jendela penuh, dan menahan plot saat ini ketika
menggambar inset.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/EMT4Plot2D-Indonesia%20(2)-002.png](images/EMT4Plot2D-Indonesia%20(2)-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar dapat dibuat dengan cara yang sama. Ada fungsi
utilitas figure() untuk ini.


## Aspek Plot

Plot bawaan menggunakan jendela plot persegi. Anda dapat mengubahnya dengan
fungsi aspect(). Jangan lupa mengatur ulang aspek tersebut nanti. Anda juga
dapat mengubah bawaan ini lewat menu "Set Aspect" ke rasio aspek tertentu atau
ke ukuran jendela grafik saat ini.


Tetapi Anda juga dapat mengubahnya untuk satu plot saja. Untuk itu, ukuran area
plot saat ini diubah, dan jendela diatur agar label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/EMT4Plot2D-Indonesia%20(2)-003.png](images/EMT4Plot2D-Indonesia%20(2)-003.png)

\>aspect();

\>reset;


Fungsi reset() memulihkan bawaan plot, termasuk rasio aspek.


# Plot 2D di Euler

EMT Math Toolbox memiliki plot 2D, baik untuk data maupun fungsi. EMT
menggunakan fungsi plot2d. Fungsi ini dapat menggambar fungsi dan data.


Plot juga dapat dibuat di Maxima menggunakan Gnuplot atau di Python menggunakan
Math Plot Lib.


Euler dapat membuat plot 2D dari


* 
ekspresi

* 
fungsi, variabel, atau kurva parametrik,

* 
vektor nilai x-y,

* 
awan titik pada bidang,

* 
kurva implisit dengan level atau daerah level.

* 
fungsi kompleks


Gaya plot mencakup berbagai gaya untuk garis dan titik, plot batang, dan plot
berarsir.


# Plot Ekspresi atau Variabel

Satu ekspresi dalam "x" (misalnya "4*x^2") atau nama fungsi (misalnya "f")
menghasilkan grafik fungsi tersebut.


Berikut contoh paling dasar, yang menggunakan rentang bawaan dan mengatur
rentang y yang sesuai agar grafik fungsi muat.


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ":", plot akan
disisipkan ke jendela teks. Jika tidak, tekan TAB untuk melihat plot jika
jendela plot tertutup.


\>plot2d("x^2"):


![images/EMT4Plot2D-Indonesia%20(2)-004.png](images/EMT4Plot2D-Indonesia%20(2)-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/EMT4Plot2D-Indonesia%20(2)-005.png](images/EMT4Plot2D-Indonesia%20(2)-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/EMT4Plot2D-Indonesia%20(2)-006.png](images/EMT4Plot2D-Indonesia%20(2)-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter yang ditugaskan berikut


* 
a,b: rentang x (bawaan -2,2)

* 
c,d: rentang y (bawaan: menyesuaikan nilai)

* 
r: sebagai alternatif, radius di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/EMT4Plot2D-Indonesia%20(2)-007.png](images/EMT4Plot2D-Indonesia%20(2)-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/EMT4Plot2D-Indonesia%20(2)-008.png](images/EMT4Plot2D-Indonesia%20(2)-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/EMT4Plot2D-Indonesia%20(2)-009.png](images/EMT4Plot2D-Indonesia%20(2)-009.png)

Alternatif untuk titik dua adalah perintah insimg(lines), yang menyisipkan plot
dengan menempati sejumlah baris teks tertentu.


Pada opsi, plot dapat diatur agar tampil


* 
di jendela terpisah yang dapat diubah ukurannya,

* 
di jendela notebook.


Gaya lain dapat dicapai dengan perintah plot yang khusus.


Bagaimanapun, tekan tombol tab untuk melihat plot jika tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada
contoh, kita menggambar x^1 sampai x^4 ke dalam 4 bagian jendela. figure(0)
mereset jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/EMT4Plot2D-Indonesia%20(2)-010.png](images/EMT4Plot2D-Indonesia%20(2)-010.png)

Pada plot2d(), tersedia gaya alternatif dengan grid=x. Sebagai gambaran, kita
tunjukkan berbagai gaya grid dalam satu gambar (lihat di bawah untuk perintah
figure()). Gaya grid=0 tidak disertakan. Gaya itu tidak menampilkan grid maupun
bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/EMT4Plot2D-Indonesia%20(2)-011.png](images/EMT4Plot2D-Indonesia%20(2)-011.png)

Jika argumen plot2d() berupa ekspresi diikuti empat bilangan, bilangan-bilangan
itu adalah rentang x dan y untuk plot.


Atau, a, b, c, d dapat ditentukan sebagai parameter yang ditugaskan seperti
a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan menggunakan
label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/EMT4Plot2D-Indonesia%20(2)-012.png](images/EMT4Plot2D-Indonesia%20(2)-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/EMT4Plot2D-Indonesia%20(2)-013.png](images/EMT4Plot2D-Indonesia%20(2)-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke jendela teks disimpan di
direktori yang sama dengan notebook, secara bawaan dalam subdirektori bernama
"images". Gambar-gambar itu juga digunakan oleh ekspor HTML.


Anda cukup menandai gambar mana pun dan menyalinnya ke clipboard dengan Ctrl-C.
Tentu saja, Anda juga dapat mengekspor grafik saat ini dengan fungsi di menu
File.


Fungsi atau ekspresi di plot2d dievaluasi secara adaptif. Untuk kecepatan lebih,
matikan plot adaptif dengan &lt;adaptive dan tentukan banyak subinterval dengan
n=... Ini hanya diperlukan pada kasus yang jarang.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/EMT4Plot2D-Indonesia%20(2)-014.png](images/EMT4Plot2D-Indonesia%20(2)-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/EMT4Plot2D-Indonesia%20(2)-015.png](images/EMT4Plot2D-Indonesia%20(2)-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d menangkap galat
ini, dan mulai menggambar segera setelah fungsi terdefinisi. Ini berlaku untuk
semua fungsi yang mengembalikan NAN di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/EMT4Plot2D-Indonesia%20(2)-016.png](images/EMT4Plot2D-Indonesia%20(2)-016.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis sehingga
jendela plot berbentuk persegi. Perhatikan bahwa secara bawaan, Euler
menggunakan ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/EMT4Plot2D-Indonesia%20(2)-017.png](images/EMT4Plot2D-Indonesia%20(2)-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/EMT4Plot2D-Indonesia%20(2)-018.png](images/EMT4Plot2D-Indonesia%20(2)-018.png)

Jika Anda memerlukan lebih banyak ruang untuk label y, panggil shrinkwindow()
dengan parameter smaller, atau atur nilai positif untuk "smaller" di plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/EMT4Plot2D-Indonesia%20(2)-019.png](images/EMT4Plot2D-Indonesia%20(2)-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai string ekspresi
sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/EMT4Plot2D-Indonesia%20(2)-020.png](images/EMT4Plot2D-Indonesia%20(2)-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/EMT4Plot2D-Indonesia%20(2)-021.png](images/EMT4Plot2D-Indonesia%20(2)-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/EMT4Plot2D-Indonesia%20(2)-022.png](images/EMT4Plot2D-Indonesia%20(2)-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/EMT4Plot2D-Indonesia%20(2)-023.png](images/EMT4Plot2D-Indonesia%20(2)-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/EMT4Plot2D-Indonesia%20(2)-024.png](images/EMT4Plot2D-Indonesia%20(2)-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/EMT4Plot2D-Indonesia%20(2)-025.png](images/EMT4Plot2D-Indonesia%20(2)-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/EMT4Plot2D-Indonesia%20(2)-026.png](images/EMT4Plot2D-Indonesia%20(2)-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/EMT4Plot2D-Indonesia%20(2)-027.png](images/EMT4Plot2D-Indonesia%20(2)-027.png)

# Fungsi dengan Satu Parameter

Fungsi plot terpenting untuk plot bidang datar adalah plot2d(). Fungsi ini
diimplementasikan dalam bahasa Euler pada berkas "plot.e", yang dimuat saat
program dimulai.


Berikut beberapa contoh yang menggunakan fungsi. Seperti biasa di EMT, untuk
fungsi yang bekerja pada fungsi atau ekspresi lain, Anda dapat meneruskan
parameter tambahan (selain x) yang bukan variabel global ke fungsi dengan
parameter titik koma atau dengan koleksi pemanggilan.


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/EMT4Plot2D-Indonesia%20(2)-028.png](images/EMT4Plot2D-Indonesia%20(2)-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/EMT4Plot2D-Indonesia%20(2)-029.png](images/EMT4Plot2D-Indonesia%20(2)-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/EMT4Plot2D-Indonesia%20(2)-030.png](images/EMT4Plot2D-Indonesia%20(2)-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/EMT4Plot2D-Indonesia%20(2)-031.png](images/EMT4Plot2D-Indonesia%20(2)-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/EMT4Plot2D-Indonesia%20(2)-032.png](images/EMT4Plot2D-Indonesia%20(2)-032.png)

Berikut ringkasan fungsi yang diterima


* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik dengan nama seperti "f"

* 
fungsi simbolik cukup dengan nama f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, nama saja
sudah cukup.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/EMT4Plot2D-Indonesia%20(2)-033.png](images/EMT4Plot2D-Indonesia%20(2)-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya sudah cukup
untuk menggambarnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/EMT4Plot2D-Indonesia%20(2)-034.png](images/EMT4Plot2D-Indonesia%20(2)-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/EMT4Plot2D-Indonesia%20(2)-035.png](images/EMT4Plot2D-Indonesia%20(2)-035.png)

Untuk gaya garis tersedia berbagai opsi.


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".

* 
color: Lihat di bawah untuk warna.

* 
thickness: Bawaannya 1.


Warna dapat dipilih sebagai salah satu warna bawaan, atau sebagai warna RGB.


* 
0..15: indeks warna bawaan.

* 
konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow

* 
rgb(red,green,blue): parameter berupa bilangan real dalam [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/EMT4Plot2D-Indonesia%20(2)-036.png](images/EMT4Plot2D-Indonesia%20(2)-036.png)

Berikut tampilan warna-warna bawaan EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/EMT4Plot2D-Indonesia%20(2)-037.png](images/EMT4Plot2D-Indonesia%20(2)-037.png)

Tetapi Anda dapat menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/EMT4Plot2D-Indonesia%20(2)-038.png](images/EMT4Plot2D-Indonesia%20(2)-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Menggambar lebih dari satu fungsi (banyak fungsi) dalam satu jendela dapat
dilakukan dengan beberapa cara. Salah satu caranya adalah menggunakan &gt;add pada
beberapa pemanggilan plot2d, kecuali pemanggilan pertama. Kita sudah menggunakan
fitur ini pada contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/EMT4Plot2D-Indonesia%20(2)-039.png](images/EMT4Plot2D-Indonesia%20(2)-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/EMT4Plot2D-Indonesia%20(2)-040.png](images/EMT4Plot2D-Indonesia%20(2)-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/EMT4Plot2D-Indonesia%20(2)-041.png](images/EMT4Plot2D-Indonesia%20(2)-041.png)

Kita tambahkan titik potong dengan sebuah label (pada posisi "cl" untuk tengah
kiri), dan sisipkan hasilnya ke notebook. Kita juga menambahkan judul pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/EMT4Plot2D-Indonesia%20(2)-042.png](images/EMT4Plot2D-Indonesia%20(2)-042.png)

Pada demo berikut, kita menggambar fungsi sinc(x)=sin(x)/x beserta ekspansi
Taylor ke-8 dan ke-16. Kita menghitung ekspansi ini dengan Maxima melalui
ekspresi simbolik.


Plot ini dibuat dalam perintah multibaris berikut dengan tiga pemanggilan
plot2d(). Pemanggilan kedua dan ketiga memakai flag &gt;add, yang membuat plot
menggunakan rentang sebelumnya.


Kita tambahkan kotak label yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/EMT4Plot2D-Indonesia%20(2)-044.png](images/EMT4Plot2D-Indonesia%20(2)-044.png)

Pada contoh berikut, kita membangkitkan Polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/EMT4Plot2D-Indonesia%20(2)-045.png](images/EMT4Plot2D-Indonesia%20(2)-045.png)

Metode kedua adalah menggunakan pasangan matriks nilai-x dan matriks nilai-y
yang berukuran sama.


Kita membangkitkan matriks nilai dengan satu Polinomial Bernstein pada setiap
baris. Untuk itu, kita cukup menggunakan vektor kolom i. Lihat pengantar tentang
bahasa matriks untuk mempelajari rincian lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/EMT4Plot2D-Indonesia%20(2)-046.png](images/EMT4Plot2D-Indonesia%20(2)-046.png)

Perhatikan bahwa parameter color dapat berupa vektor. Maka setiap warna
digunakan untuk setiap baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/EMT4Plot2D-Indonesia%20(2)-047.png](images/EMT4Plot2D-Indonesia%20(2)-047.png)

Metode lain adalah menggunakan vektor ekspresi (string). Anda kemudian dapat
menggunakan larik warna, larik gaya, dan larik ketebalan dengan panjang yang
sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/EMT4Plot2D-Indonesia%20(2)-048.png](images/EMT4Plot2D-Indonesia%20(2)-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/EMT4Plot2D-Indonesia%20(2)-049.png](images/EMT4Plot2D-Indonesia%20(2)-049.png)

Kita dapat memperoleh vektor seperti itu dari Maxima menggunakan makelist() dan
mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/EMT4Plot2D-Indonesia%20(2)-050.png](images/EMT4Plot2D-Indonesia%20(2)-050.png)

Alternatif lain adalah menggunakan bahasa matriks Euler.


Jika suatu ekspresi menghasilkan matriks fungsi, dengan satu fungsi pada setiap
baris, semua fungsi tersebut akan digambar dalam satu plot.


Untuk itu, gunakan vektor parameter berupa vektor kolom. Jika larik warna
ditambahkan, larik tersebut akan digunakan untuk setiap baris plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/EMT4Plot2D-Indonesia%20(2)-051.png](images/EMT4Plot2D-Indonesia%20(2)-051.png)

Ekspresi dan fungsi satu baris dapat melihat variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu menggunakan fungsi
dengan parameter tambahan, dan meneruskan parameter ini sebagai parameter titik
koma.


Pastikan menaruh semua parameter yang ditugaskan di akhir perintah plot2d. Pada
contoh, kita meneruskan a=5 ke fungsi f, yang kita gambar dari -10 sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/EMT4Plot2D-Indonesia%20(2)-052.png](images/EMT4Plot2D-Indonesia%20(2)-052.png)

Atau, gunakan koleksi berisi nama fungsi dan semua parameter tambahan. Daftar
khusus ini disebut koleksi pemanggilan, dan itulah cara yang disarankan untuk
meneruskan argumen ke fungsi yang sendiri diteruskan sebagai argumen ke fungsi
lain.


Pada contoh berikut, kita menggunakan perulangan untuk menggambar beberapa
fungsi (lihat tutorial tentang pemrograman untuk perulangan for).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/EMT4Plot2D-Indonesia%20(2)-053.png](images/EMT4Plot2D-Indonesia%20(2)-053.png)

Kita dapat memperoleh hasil yang sama dengan cara berikut menggunakan bahasa
matriks EMT. Setiap baris matriks f(x,a) adalah satu fungsi. Selain itu, kita
dapat mengatur warna untuk setiap baris matriks. Klik dua kali pada fungsi
getspectral() untuk penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/EMT4Plot2D-Indonesia%20(2)-054.png](images/EMT4Plot2D-Indonesia%20(2)-054.png)

## Label Teks

Hiasan sederhana dapat berupa


* 
judul dengan title="..."

* 
label x dan y dengan xl="...", yl="..."

* 
label teks lain dengan label("...",x,y)


Perintah label akan menggambar pada plot saat ini di koordinat plot (x,y).
Perintah ini dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/EMT4Plot2D-Indonesia%20(2)-055.png](images/EMT4Plot2D-Indonesia%20(2)-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/EMT4Plot2D-Indonesia%20(2)-056.png](images/EMT4Plot2D-Indonesia%20(2)-056.png)

Ada juga fungsi labelbox(), yang dapat menampilkan fungsi-fungsi dan sebuah
teks. Fungsi ini menerima vektor string dan warna, satu item untuk setiap
fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/EMT4Plot2D-Indonesia%20(2)-057.png](images/EMT4Plot2D-Indonesia%20(2)-057.png)

Kotak ini secara bawaan berlabuh di kanan atas, tetapi &gt;left menjangkarkannya di
kiri atas. Anda dapat memindahkannya ke tempat mana pun yang Anda suka. Posisi
jangkar adalah sudut kanan atas kotak, dan bilangannya adalah pecahan dari
ukuran jendela grafik. Lebarnya otomatis.


Untuk plot titik, kotak label juga dapat digunakan. Tambahkan parameter &gt;points,
atau vektor flag, satu untuk setiap label.


Pada contoh berikut, hanya ada satu fungsi. Jadi kita dapat menggunakan string
sebagai pengganti vektor string. Kita atur warna teks menjadi hitam untuk contoh
ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/EMT4Plot2D-Indonesia%20(2)-058.png](images/EMT4Plot2D-Indonesia%20(2)-058.png)

Gaya plot ini juga tersedia di statplot(). Seperti pada plot2d(), warna dapat
diatur untuk setiap baris plot. Ada lebih banyak plot khusus untuk keperluan
statistik (lihat tutorial tentang statistika).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/EMT4Plot2D-Indonesia%20(2)-059.png](images/EMT4Plot2D-Indonesia%20(2)-059.png)

Fungsi yang serupa adalah textbox().


Lebarnya secara bawaan adalah lebar maksimum baris-baris teks. Tetapi pengguna
juga dapat mengaturnya.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/EMT4Plot2D-Indonesia%20(2)-060.png](images/EMT4Plot2D-Indonesia%20(2)-060.png)

Label teks, judul, kotak label, dan teks lain dapat memuat string Unicode (lihat
sintaks EMT untuk informasi lebih lanjut tentang string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/EMT4Plot2D-Indonesia%20(2)-061.png](images/EMT4Plot2D-Indonesia%20(2)-061.png)

Label pada sumbu x dan y dapat vertikal, begitu juga sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/EMT4Plot2D-Indonesia%20(2)-062.png](images/EMT4Plot2D-Indonesia%20(2)-062.png)

## LaTeX

Anda juga dapat menggambar rumus LaTeX jika sistem LaTeX terpasang. Saya
menyarankan MiKTeX. Path ke program "latex" dan "dvipng" harus berada di path
sistem, atau Anda harus mengatur LaTeX di menu opsi.


Perhatikan bahwa mem-parse LaTeX itu lambat. Jika Anda ingin menggunakan LaTeX
pada plot animasi, sebaiknya panggil latex() sekali sebelum perulangan dan
gunakan hasilnya (gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label x dan y, sebuah label,
sebuah kotak label, dan judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/EMT4Plot2D-Indonesia%20(2)-063.png](images/EMT4Plot2D-Indonesia%20(2)-063.png)

Sering kali kita menginginkan jarak yang tidak konformal dan label teks pada
sumbu x. Kita dapat menggunakan xaxis() dan yaxis() seperti yang akan
ditunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan grid=4, lalu
menambahkan grid dengan ygrid() dan xgrid(). Pada contoh berikut, kita
menggunakan tiga string LaTeX untuk label pada sumbu x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/EMT4Plot2D-Indonesia%20(2)-064.png](images/EMT4Plot2D-Indonesia%20(2)-064.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu menggunakan fungsi untuk vektor. Untuk plot, hal ini
tidak diperlukan. Tetapi untuk menunjukkan bahwa vektorisasi berguna, kita
menambahkan beberapa titik kunci pada plot di x=-1, x=0 dan x=1.


Pada plot berikut, kita juga memasukkan kode LaTeX. Kita menggunakannya untuk
dua label dan sebuah kotak teks. Tentu saja, Anda hanya dapat menggunakan LaTeX
jika LaTeX terpasang dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/EMT4Plot2D-Indonesia%20(2)-065.png](images/EMT4Plot2D-Indonesia%20(2)-065.png)

## Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna
memperbesar dan menggeser plot dengan tombol kursor atau mouse. Pengguna dapat


* 
memperbesar/memperkecil dengan + atau -

* 
menggeser plot dengan tombol kursor

* 
memilih jendela plot dengan mouse

* 
mengembalikan tampilan dengan spasi

* 
keluar dengan return


Tombol spasi akan mengembalikan plot ke jendela plot semula.


Saat menggambar data, flag &gt;user hanya akan menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/EMT4Plot2D-Indonesia%20(2)-066.png](images/EMT4Plot2D-Indonesia%20(2)-066.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/EMT4Plot2D-Indonesia%20(2)-067.png](images/EMT4Plot2D-Indonesia%20(2)-067.png)

Berikut ini mendemonstrasikan cara interaksi pengguna yang lebih lanjut (lihat
tutorial tentang pemrograman untuk rinciannya).


Fungsi bawaan mousedrag() menunggu peristiwa mouse atau keyboard. Fungsi ini
melaporkan mouse ditekan, mouse digerakkan atau mouse dilepas, serta penekanan
tombol. Fungsi dragpoints() memanfaatkannya, dan memungkinkan pengguna menyeret
titik mana pun dalam plot.


Pertama kita memerlukan fungsi plot. Sebagai contoh, kita melakukan interpolasi
pada 5 titik dengan polinomial. Fungsi ini harus menggambar pada area plot yang
tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang diteruskan ke
evaluasi fungsi interp(). Tanpa ini, kita harus menulis fungsi plotinterp()
terlebih dahulu yang mengakses nilai-nilai secara global.


Sekarang kita bangkitkan beberapa nilai acak, dan biarkan pengguna menyeret
titik-titiknya.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/EMT4Plot2D-Indonesia%20(2)-068.png](images/EMT4Plot2D-Indonesia%20(2)-068.png)

Ada juga fungsi yang menggambar fungsi lain bergantung pada vektor parameter,
dan memungkinkan pengguna menyesuaikan parameter tersebut.


Pertama kita memerlukan fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama parameter, nilai awal, dan matriks rentang
berukuran nx2, secara opsional dengan baris judul. Ada slider interaktif yang
dapat mengatur nilai oleh pengguna. Fungsi dragvalues() menyediakannya.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/EMT4Plot2D-Indonesia%20(2)-069.png](images/EMT4Plot2D-Indonesia%20(2)-069.png)

Nilai yang diseret dapat dibatasi menjadi bilangan bulat. Sebagai contoh, kita
menulis fungsi plot yang menggambar polinomial Taylor berderajat n untuk fungsi
kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita biarkan derajat n bervariasi dari 0 sampai 20 dalam 20 langkah.
Hasil dragvalues() digunakan untuk menggambar sketsa dengan n tersebut, dan
menyisipkan plot ke notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/EMT4Plot2D-Indonesia%20(2)-070.png](images/EMT4Plot2D-Indonesia%20(2)-070.png)

Berikut demonstrasi sederhana fungsi tersebut. Pengguna dapat menggambar di atas
jendela plot, meninggalkan jejak titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan, EMT menghitung tanda sumbu secara otomatis dan menambahkan label
pada setiap tanda. Hal ini dapat diubah dengan parameter grid. Gaya bawaan sumbu
dan label dapat dimodifikasi. Selain itu, label dan judul dapat ditambahkan
secara manual. Untuk mengembalikan ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/EMT4Plot2D-Indonesia%20(2)-071.png](images/EMT4Plot2D-Indonesia%20(2)-071.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur bingkai menjadi
berwarna biru.


Jika Anda ingin tanda sumbu sendiri, Anda dapat menggunakan style=0, dan
menambahkan semuanya kemudian.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/EMT4Plot2D-Indonesia%20(2)-072.png](images/EMT4Plot2D-Indonesia%20(2)-072.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/EMT4Plot2D-Indonesia%20(2)-073.png](images/EMT4Plot2D-Indonesia%20(2)-073.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/EMT4Plot2D-Indonesia%20(2)-074.png](images/EMT4Plot2D-Indonesia%20(2)-074.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc" berarti
tengah bawah (lower center). Ini mengatur posisi label relatif terhadap
koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/EMT4Plot2D-Indonesia%20(2)-075.png](images/EMT4Plot2D-Indonesia%20(2)-075.png)

Ada juga kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/EMT4Plot2D-Indonesia%20(2)-076.png](images/EMT4Plot2D-Indonesia%20(2)-076.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/EMT4Plot2D-Indonesia%20(2)-077.png](images/EMT4Plot2D-Indonesia%20(2)-077.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/EMT4Plot2D-Indonesia%20(2)-078.png](images/EMT4Plot2D-Indonesia%20(2)-078.png)

Untuk kendali yang lebih besar lagi, sumbu x dan sumbu y dapat dibuat secara
manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi memerlukan
ruang untuk label di luar jendela plot. Gunakan shrinkwindow() atau reset()
untuk mengembalikan ke bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/EMT4Plot2D-Indonesia%20(2)-079.png](images/EMT4Plot2D-Indonesia%20(2)-079.png)

Berikut contoh lain, di mana string Unicode digunakan dan sumbu berada di luar
area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/EMT4Plot2D-Indonesia%20(2)-080.png](images/EMT4Plot2D-Indonesia%20(2)-080.png)

# Menggambar Data 2D

Jika x dan y adalah vektor data, data tersebut akan digunakan sebagai koordinat
x dan y suatu kurva. Dalam hal ini, a, b, c, dan d, atau radius r dapat
ditentukan, atau jendela plot akan menyesuaikan diri secara otomatis dengan
data. Atau, &gt;square dapat diatur untuk mempertahankan rasio aspek persegi.


Menggambar ekspresi hanyalah singkatan dari plot data. Untuk plot data, Anda
memerlukan satu atau lebih baris nilai-x, dan satu atau lebih baris nilai-y.
Dari rentang dan nilai-x, fungsi plot2d akan menghitung data yang digambar,
secara bawaan dengan evaluasi adaptif fungsi. Untuk plot titik gunakan
"&gt;points", untuk campuran garis dan titik gunakan "&gt;addpoints".


Tetapi Anda dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi.

* 
Matriks untuk x dan y digambar baris demi baris.


Berikut contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/EMT4Plot2D-Indonesia%20(2)-081.png](images/EMT4Plot2D-Indonesia%20(2)-081.png)

Data juga dapat digambar sebagai titik. Gunakan points=true untuk ini. Plot
bekerja seperti poligon, tetapi hanya menggambar sudut-sudutnya.


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#",
* "o#",
* "..#", "#", "|".


Untuk menggambar himpunan titik gunakan &gt;points. Jika warna berupa vektor warna,
setiap titik mendapat warna berbeda. Untuk matriks koordinat dan vektor kolom,
warna berlaku untuk baris-baris matriks.


Parameter &gt;addpoints menambahkan titik pada ruas garis untuk plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/EMT4Plot2D-Indonesia%20(2)-082.png](images/EMT4Plot2D-Indonesia%20(2)-082.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/EMT4Plot2D-Indonesia%20(2)-083.png](images/EMT4Plot2D-Indonesia%20(2)-083.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat menggambar kurva atau kurva
berarsir.


* 
filled=true mengarsir plot.

* 
style="...": Pilih dari "#", "/", "\", "\/".

* 
fillcolor: Lihat di atas untuk warna yang tersedia.


Warna arsiran ditentukan oleh argumen "fillcolor", dan &lt;outline opsional
mencegah penggambaran batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/EMT4Plot2D-Indonesia%20(2)-084.png](images/EMT4Plot2D-Indonesia%20(2)-084.png)

Pada contoh berikut, kita menggambar elips berarsir dan dua segi enam berarsir
menggunakan kurva tertutup dengan 6 titik dengan gaya arsiran berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/EMT4Plot2D-Indonesia%20(2)-085.png](images/EMT4Plot2D-Indonesia%20(2)-085.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/EMT4Plot2D-Indonesia%20(2)-086.png](images/EMT4Plot2D-Indonesia%20(2)-086.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/EMT4Plot2D-Indonesia%20(2)-087.png](images/EMT4Plot2D-Indonesia%20(2)-087.png)

Contoh lain adalah segi tujuh, yang kita buat dengan 7 titik pada lingkaran
satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/EMT4Plot2D-Indonesia%20(2)-088.png](images/EMT4Plot2D-Indonesia%20(2)-088.png)

Berikut adalah himpunan nilai maksimum dari empat kondisi linear yang kurang
dari atau sama dengan 3. Ini adalah A[k].v&lt;=3 untuk semua baris A. Agar sudutnya
bagus, kita menggunakan n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/EMT4Plot2D-Indonesia%20(2)-089.png](images/EMT4Plot2D-Indonesia%20(2)-089.png)

Poin utama bahasa matriks adalah memungkinkan pembuatan tabel fungsi dengan
mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);




Sekarang kita memiliki vektor x dan y berisi nilai. plot2d() dapat menggambar
nilai-nilai ini sebagai kurva yang menghubungkan titik-titik. Plot dapat
diarsir. Dalam kasus ini hasilnya bagus berkat aturan lilitan (winding rule),
yang digunakan untuk arsiran.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/EMT4Plot2D-Indonesia%20(2)-090.png](images/EMT4Plot2D-Indonesia%20(2)-090.png)

Vektor interval digambar terhadap nilai x sebagai daerah berarsir di antara
nilai bawah dan atas interval.


Ini dapat berguna untuk menggambar galat perhitungan. Tetapi juga dapat
digunakan untuk menggambar galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/EMT4Plot2D-Indonesia%20(2)-091.png](images/EMT4Plot2D-Indonesia%20(2)-091.png)

Jika x adalah vektor terurut, dan y adalah vektor interval, maka plot2d akan
menggambar rentang interval berarsir pada bidang. Gaya arsiran sama dengan gaya
poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/EMT4Plot2D-Indonesia%20(2)-092.png](images/EMT4Plot2D-Indonesia%20(2)-092.png)

Dimungkinkan untuk mengarsir daerah nilai untuk fungsi tertentu. Untuk itu,
level harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris kedua
berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/EMT4Plot2D-Indonesia%20(2)-093.png](images/EMT4Plot2D-Indonesia%20(2)-093.png)



Kita juga dapat mengarsir rentang nilai seperti


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/EMT4Plot2D-Indonesia%20(2)-094.png](images/EMT4Plot2D-Indonesia%20(2)-094.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/EMT4Plot2D-Indonesia%20(2)-095.png](images/EMT4Plot2D-Indonesia%20(2)-095.png)

# Grafik Fungsi Parametrik

Nilai-x tidak perlu terurut. (x,y) hanya menggambarkan kurva. Jika x terurut,
kurva tersebut adalah grafik fungsi.


Pada contoh berikut, kita menggambar spiral


Kita perlu menggunakan sangat banyak titik agar tampak mulus atau menggunakan
fungsi adaptive() untuk mengevaluasi ekspresi (lihat fungsi adaptive() untuk
rincian lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/EMT4Plot2D-Indonesia%20(2)-096.png](images/EMT4Plot2D-Indonesia%20(2)-096.png)

Atau, dimungkinkan menggunakan dua ekspresi untuk kurva. Berikut menggambar
kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/EMT4Plot2D-Indonesia%20(2)-097.png](images/EMT4Plot2D-Indonesia%20(2)-097.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/EMT4Plot2D-Indonesia%20(2)-098.png](images/EMT4Plot2D-Indonesia%20(2)-098.png)

Pada contoh berikut, kita menggambar kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/EMT4Plot2D-Indonesia%20(2)-099.png](images/EMT4Plot2D-Indonesia%20(2)-099.png)

# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat digambar. Maka titik-titik grid akan
dihubungkan. Jika banyak garis grid ditentukan (atau vektor 1x2 garis grid) pada
argumen cgrid, hanya garis grid tersebut yang terlihat.


Matriks bilangan kompleks akan otomatis digambar sebagai grid pada bidang
kompleks.


Pada contoh berikut, kita menggambar bayangan lingkaran satuan di bawah fungsi
eksponensial. Parameter cgrid menyembunyikan sebagian kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/EMT4Plot2D-Indonesia%20(2)-100.png](images/EMT4Plot2D-Indonesia%20(2)-100.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/EMT4Plot2D-Indonesia%20(2)-101.png](images/EMT4Plot2D-Indonesia%20(2)-101.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/EMT4Plot2D-Indonesia%20(2)-102.png](images/EMT4Plot2D-Indonesia%20(2)-102.png)

Vektor bilangan kompleks otomatis digambar sebagai kurva pada bidang kompleks
dengan bagian real dan bagian imajiner.


Pada contoh, kita menggambar lingkaran satuan dengan


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/EMT4Plot2D-Indonesia%20(2)-103.png](images/EMT4Plot2D-Indonesia%20(2)-103.png)

# Plot Statistik

Ada banyak fungsi yang khusus untuk plot statistik. Salah satu plot yang sering
digunakan adalah plot kolom.


Jumlah kumulatif nilai-nilai berdistribusi normal 0-1 menghasilkan jalan acak.


\>plot2d(cumsum(randnormal(1,1000))):


![images/EMT4Plot2D-Indonesia%20(2)-104.png](images/EMT4Plot2D-Indonesia%20(2)-104.png)

Menggunakan dua baris menunjukkan jalan acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/EMT4Plot2D-Indonesia%20(2)-105.png](images/EMT4Plot2D-Indonesia%20(2)-105.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/EMT4Plot2D-Indonesia%20(2)-106.png](images/EMT4Plot2D-Indonesia%20(2)-106.png)

Plot ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/EMT4Plot2D-Indonesia%20(2)-107.png](images/EMT4Plot2D-Indonesia%20(2)-107.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/EMT4Plot2D-Indonesia%20(2)-108.png](images/EMT4Plot2D-Indonesia%20(2)-108.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/EMT4Plot2D-Indonesia%20(2)-109.png](images/EMT4Plot2D-Indonesia%20(2)-109.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/EMT4Plot2D-Indonesia%20(2)-110.png](images/EMT4Plot2D-Indonesia%20(2)-110.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/EMT4Plot2D-Indonesia%20(2)-111.png](images/EMT4Plot2D-Indonesia%20(2)-111.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/EMT4Plot2D-Indonesia%20(2)-112.png](images/EMT4Plot2D-Indonesia%20(2)-112.png)

Untuk menggambar distribusi statistik eksperimental, Anda dapat menggunakan
distribution=n pada plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/EMT4Plot2D-Indonesia%20(2)-113.png](images/EMT4Plot2D-Indonesia%20(2)-113.png)

Atau Anda dapat menghitung distribusi dari data dan menggambar hasilnya dengan
&gt;bar pada plot3d, atau dengan plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/EMT4Plot2D-Indonesia%20(2)-114.png](images/EMT4Plot2D-Indonesia%20(2)-114.png)

Fungsi statplot() mengatur gaya dengan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/EMT4Plot2D-Indonesia%20(2)-115.png](images/EMT4Plot2D-Indonesia%20(2)-115.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/EMT4Plot2D-Indonesia%20(2)-116.png](images/EMT4Plot2D-Indonesia%20(2)-116.png)

Selain itu, data dapat digambar sebagai batang. Dalam hal ini, x harus terurut
dan satu elemen lebih panjang daripada y. Batang akan membentang dari x[i] ke
x[i+1] dengan nilai y[i]. Jika x berukuran sama dengan y, x akan diperpanjang
satu elemen dengan jarak terakhir.


Gaya arsiran dapat digunakan seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/EMT4Plot2D-Indonesia%20(2)-117.png](images/EMT4Plot2D-Indonesia%20(2)-117.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat diberikan
secara eksplisit pada xv dan yv, atau dapat dihitung dari distribusi empiris
pada xv dengan &gt;distribution (atau distribution=n). Histogram nilai xv akan
dihitung otomatis dengan &gt;histogram. Jika &gt;even ditentukan, nilai xv akan
dihitung dalam interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/EMT4Plot2D-Indonesia%20(2)-118.png](images/EMT4Plot2D-Indonesia%20(2)-118.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/EMT4Plot2D-Indonesia%20(2)-119.png](images/EMT4Plot2D-Indonesia%20(2)-119.png)

\>columnsplot(m,k):


![images/EMT4Plot2D-Indonesia%20(2)-120.png](images/EMT4Plot2D-Indonesia%20(2)-120.png)

\>plot2d(random(600)\*6,histogram=6):


![images/EMT4Plot2D-Indonesia%20(2)-121.png](images/EMT4Plot2D-Indonesia%20(2)-121.png)

Untuk distribusi, ada parameter distribution=n, yang menghitung nilai secara
otomatis dan mencetak distribusi relatif dengan n subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/EMT4Plot2D-Indonesia%20(2)-122.png](images/EMT4Plot2D-Indonesia%20(2)-122.png)

Dengan parameter even=true, ini akan menggunakan interval bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/EMT4Plot2D-Indonesia%20(2)-123.png](images/EMT4Plot2D-Indonesia%20(2)-123.png)

Perhatikan bahwa ada banyak plot statistik yang mungkin berguna. Lihat tutorial
tentang statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/EMT4Plot2D-Indonesia%20(2)-124.png](images/EMT4Plot2D-Indonesia%20(2)-124.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/EMT4Plot2D-Indonesia%20(2)-125.png](images/EMT4Plot2D-Indonesia%20(2)-125.png)

Ada juga banyak plot khusus untuk statistik. Boxplot menunjukkan kuartil
distribusi ini dan banyak pencilan. Menurut definisi, pencilan pada boxplot
adalah data yang melebihi 1.5 kali rentang 50% tengah plot.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/EMT4Plot2D-Indonesia%20(2)-126.png](images/EMT4Plot2D-Indonesia%20(2)-126.png)

# Fungsi Implisit

Plot implisit menunjukkan garis level yang menyelesaikan f(x,y)=level, di mana
"level" dapat berupa satu nilai atau vektor nilai. Jika level="auto", akan ada
nc garis level, yang tersebar merata antara minimum dan maksimum fungsi. Warna
lebih gelap atau lebih terang dapat ditambahkan dengan &gt;hue untuk menunjukkan
nilai fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi dengan
parameter x dan y, atau, alternatifnya, xv dapat berupa matriks nilai.


Euler dapat menandai garis level


dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c Anda dapat
menggunakan plot2d() dengan plot implisitnya pada bidang. Parameter untuk c
adalah level=c, di mana c dapat berupa vektor garis level. Selain itu, skema
warna dapat digambar di latar belakang untuk menunjukkan nilai fungsi pada
setiap titik dalam plot. Parameter "n" menentukan kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/EMT4Plot2D-Indonesia%20(2)-127.png](images/EMT4Plot2D-Indonesia%20(2)-127.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/EMT4Plot2D-Indonesia%20(2)-128.png](images/EMT4Plot2D-Indonesia%20(2)-128.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/EMT4Plot2D-Indonesia%20(2)-129.png](images/EMT4Plot2D-Indonesia%20(2)-129.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/EMT4Plot2D-Indonesia%20(2)-130.png](images/EMT4Plot2D-Indonesia%20(2)-130.png)

Ini juga berlaku untuk plot data. Tetapi Anda harus menentukan rentang untuk
label sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/EMT4Plot2D-Indonesia%20(2)-131.png](images/EMT4Plot2D-Indonesia%20(2)-131.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/EMT4Plot2D-Indonesia%20(2)-132.png](images/EMT4Plot2D-Indonesia%20(2)-132.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/EMT4Plot2D-Indonesia%20(2)-133.png](images/EMT4Plot2D-Indonesia%20(2)-133.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/EMT4Plot2D-Indonesia%20(2)-134.png](images/EMT4Plot2D-Indonesia%20(2)-134.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/EMT4Plot2D-Indonesia%20(2)-135.png](images/EMT4Plot2D-Indonesia%20(2)-135.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/EMT4Plot2D-Indonesia%20(2)-136.png](images/EMT4Plot2D-Indonesia%20(2)-136.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/EMT4Plot2D-Indonesia%20(2)-137.png](images/EMT4Plot2D-Indonesia%20(2)-137.png)

Kita juga dapat mengarsir himpunan


dengan rentang level.


Dimungkinkan untuk mengarsir daerah nilai untuk fungsi tertentu. Untuk itu,
level harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris kedua
berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/EMT4Plot2D-Indonesia%20(2)-138.png](images/EMT4Plot2D-Indonesia%20(2)-138.png)

Plot implisit juga dapat menunjukkan rentang level. Maka level harus berupa
matriks 2xn interval level, di mana baris pertama berisi awal dan baris kedua
berisi akhir setiap interval. Atau, vektor baris sederhana dapat digunakan untuk
level, dan parameter dl memperluas nilai level menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/EMT4Plot2D-Indonesia%20(2)-139.png](images/EMT4Plot2D-Indonesia%20(2)-139.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/EMT4Plot2D-Indonesia%20(2)-140.png](images/EMT4Plot2D-Indonesia%20(2)-140.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/EMT4Plot2D-Indonesia%20(2)-141.png](images/EMT4Plot2D-Indonesia%20(2)-141.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/EMT4Plot2D-Indonesia%20(2)-142.png](images/EMT4Plot2D-Indonesia%20(2)-142.png)

Dimungkinkan juga menandai daerah


Ini dilakukan dengan menambahkan level dengan dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/EMT4Plot2D-Indonesia%20(2)-143.png](images/EMT4Plot2D-Indonesia%20(2)-143.png)

Dimungkinkan menentukan level tertentu. Misalnya, kita dapat menggambar solusi
persamaan seperti


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/EMT4Plot2D-Indonesia%20(2)-144.png](images/EMT4Plot2D-Indonesia%20(2)-144.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Di sini tidak ada grid atau tanda sumbu. Selain itu, kita menggunakan jendela
penuh untuk plot.


Kita memanggil reset sebelum menguji plot ini untuk memulihkan bawaan grafik.
Ini tidak diperlukan jika Anda yakin plot Anda berfungsi.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/EMT4Plot2D-Indonesia%20(2)-145.png](images/EMT4Plot2D-Indonesia%20(2)-145.png)

Kadang-kadang, Anda mungkin ingin menggambar sesuatu yang tidak dapat dilakukan
plot2d, tetapi hampir.


Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat membuat
plot logaritmik, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai-nilai berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/EMT4Plot2D-Indonesia%20(2)-146.png](images/EMT4Plot2D-Indonesia%20(2)-146.png)

Mari kita animasikan kurva 2D menggunakan plot langsung. Perintah plot(x,y)
cukup menggambar kurva ke jendela plot. setplot(a,b,c,d) mengatur jendela ini.


Fungsi wait(0) memaksa plot muncul pada jendela grafik. Jika tidak, penggambaran
ulang terjadi pada selang waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter "logplot" untuk skala logaritmik. Plot logaritmik
dapat digambar dengan skala logaritmik pada y dengan logplot=1, atau dengan
skala logaritmik pada x dan y dengan logplot=2, atau pada x dengan logplot=3.


* 
logplot=1: y-logaritmik

* 
logplot=2: x-y-logaritmik

* 
logplot=3: x-logaritmik


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/EMT4Plot2D-Indonesia%20(2)-147.png](images/EMT4Plot2D-Indonesia%20(2)-147.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/EMT4Plot2D-Indonesia%20(2)-148.png](images/EMT4Plot2D-Indonesia%20(2)-148.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/EMT4Plot2D-Indonesia%20(2)-149.png](images/EMT4Plot2D-Indonesia%20(2)-149.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/EMT4Plot2D-Indonesia%20(2)-150.png](images/EMT4Plot2D-Indonesia%20(2)-150.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/EMT4Plot2D-Indonesia%20(2)-151.png](images/EMT4Plot2D-Indonesia%20(2)-151.png)

Ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/EMT4Plot2D-Indonesia%20(2)-152.png](images/EMT4Plot2D-Indonesia%20(2)-152.png)

# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Fungsi serbaguna untuk plot pada bidang (plot 2D). Fungsi ini dapat membuat plot
fungsi satu variabel, plot data, kurva pada bidang, plot batang, grid bilangan
kompleks, dan plot implisit fungsi dua variabel.


Parameter




x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : Area plot (bawaan a=-2,b=2)


r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r dapat berupa vektor [rx,ry] atau vektor [rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : Tentukan rentang y secara otomatis (bawaan)


square    : jika true, usahakan rentang x-y persegi


n         : banyak interval (bawaan adaptif)


grid      : 0 = tanpa grid dan label,


            1 = hanya sumbu,


            2 = grid normal (lihat di bawah untuk banyak garis grid)


            3 = sumbu di dalam


            4 = tanpa grid


            5 = grid penuh termasuk margin


            6 = tanda pada bingkai


            7 = hanya sumbu


            8 = hanya sumbu, tanda kecil


frame     : 0 = tanpa bingkai


framecolor: warna bingkai dan grid


margin    : bilangan antara 0 dan 0.4 untuk margin di sekitar plot


color     : Warna kurva. Jika berupa vektor warna,


            akan digunakan untuk setiap baris matriks plot. Pada kasus


            plot titik, harus berupa vektor kolom. Jika vektor baris atau


            matriks warna penuh digunakan untuk plot titik, akan digunakan


            untuk setiap titik data.


thickness : ketebalan garis untuk kurva


            Nilai ini dapat lebih kecil dari 1 untuk garis yang sangat tipis.


style     : Gaya plot untuk garis, penanda, dan arsiran.


            Untuk titik gunakan


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (bentuk berarsir)


            "[]w", "&lt;&gt;w", "ow" (tidak transparan)


            Untuk garis gunakan


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            Untuk poligon berarsir atau plot batang gunakan


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : gambar titik tunggal alih-alih ruas garis


addpoints : jika true, gambar ruas garis dan titik


add       : tambahkan plot ke plot yang ada


user      : aktifkan interaksi pengguna untuk fungsi


delta     : ukuran langkah untuk interaksi pengguna


bar       : plot batang (x adalah batas interval, y nilai interval)


histogram : gambar frekuensi x pada n subinterval


distribution=n : gambar distribusi x dengan n subinterval


even      : gunakan nilai bilangan bulat untuk histogram otomatis.


steps     : gambar fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : gunakan plot adaptif (n adalah banyak langkah minimum)


level     : gambar garis level fungsi implisit dua variabel


outline   : gambar batas rentang level.




Jika nilai level berupa matriks 2xn, rentang level akan digambar dengan warna
menggunakan gaya arsiran yang diberikan. Jika outline bernilai true, akan
digambar dengan warna kontur. Dengan fitur ini, daerah f(x,y) di antara batas
tertentu dapat ditandai.




hue       : tambahkan warna hue pada plot level untuk menunjukkan


            nilai fungsi


contour   : Gunakan plot level dengan level otomatis


nc        : banyak garis level otomatis


title     : judul plot (bawaan "")


xl, yl    : label untuk sumbu x dan y


smaller   : jika &gt;0, akan ada lebih banyak ruang di kiri untuk label.


vertical  :


  Mengaktifkan atau mematikan label vertikal. Ini mengubah variabel global


  verticallabels secara lokal untuk satu plot. Nilai 1 hanya mengatur teks


  vertikal, nilai 2 menggunakan label numerik vertikal pada sumbu y.


filled    : arsir plot kurva


fillcolor : warna arsiran untuk batang dan kurva berarsir


outline   : batas untuk poligon berarsir


logplot   : atur plot logaritmik


            1 = logplot pada y,


            2 = logplot pada xy,


            3 = logplot pada x


own       :


  String yang menunjuk ke rutin plot sendiri. Dengan &gt;user, Anda mendapat


  interaksi pengguna yang sama seperti pada plot2d. Rentang akan diatur


  sebelum setiap pemanggilan fungsi Anda.


maps      : petakan ekspresi (0 lebih cepat), fungsi selalu dipetakan.


contourcolor : warna garis kontur


contourwidth : lebar garis kontur


clipping  : mengaktifkan pemotongan (bawaan true)


title     :


  Ini dapat digunakan untuk menjelaskan plot. Judul akan muncul di atas


  plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan dengan


  xl="string" atau yl="string". Label lain dapat ditambahkan dengan


  fungsi label() atau labelbox(). Judul dapat berupa string unicode atau


  gambar rumus Latex.


cgrid     :


  Menentukan banyak garis grid untuk plot grid kompleks. Sebaiknya


  merupakan pembagi dari ukuran matriks dikurangi 1 (banyak subinterval).


  cgrid dapat berupa vektor [cx,cy].


Ikhtisar


Fungsi ini dapat menggambar


* 
ekspresi, koleksi pemanggilan, atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
plot batang,

* 
grid kompleks,

* 
poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() akan menghitung nilai
pada rentang yang diberikan menggunakan fungsi atau ekspresi tersebut. Ekspresi
harus berupa ekspresi dalam variabel x. Rentang harus ditentukan pada parameter
a dan b kecuali rentang bawaan [-2,2] yang digunakan. Rentang y akan dihitung
otomatis, kecuali c dan d ditentukan, atau radius r, yang menghasilkan rentang
[-r,r] untuk x dan y. Untuk plot fungsi, plot2d akan menggunakan evaluasi
adaptif secara bawaan. Untuk mempercepat plot fungsi yang rumit, matikan dengan
&lt;adaptive, dan secara opsional kurangi banyak interval n. Selain itu, plot2d()
secara bawaan menggunakan pemetaan, yaitu menghitung elemen plot satu per satu.
Jika ekspresi atau fungsi Anda dapat menangani vektor x, Anda dapat mematikannya
dengan &lt;maps untuk evaluasi lebih cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen. Jika fungsi
atau ekspresi untuk xv dan yv ditentukan, plot2d() akan menghitung kurva dengan
nilai xv sebagai koordinat x dan nilai yv sebagai koordinat y. Dalam kasus ini,
rentang harus ditentukan untuk parameter dengan xmin, xmax. Ekspresi yang ada
dalam string harus selalu berupa ekspresi dalam variabel parameter x.


