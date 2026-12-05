# Latihan Statistika dengan EMT
disusun dari topik-topik materinya dan dikerjakan satu per satu.
Jalankan baris perintah (diawali tanda &gt;) satu per satu dengan Enter.


=====================================================================
* Latihan 1: Statistika Deskriptif
=====================================================================
Soal: Data nilai ujian 12 siswa berikut. Hitung median, rata-rata, simpangan
baku, gambar boxplot, dan hitung peluang nilai &gt; 85 jika data dianggap
berdistribusi normal.


\>N=[78,82,90,65,88,73,95,80,84,70,86,79];

\>median(N), mean(N), dev(N)


    81
    80.8333333333
    8.61112740305

\>aspect(1.75); boxplot(N):


![images/Latihan_EMT4Statistika%20(1)-001.png](images/Latihan_EMT4Statistika%20(1)-001.png)

\>print((1-normaldis(85,mean(N),dev(N)))\*100,2,unit=" %")


         31.42 %

Banyak siswa dengan nilai di atas rata-rata:


\>sum(N\>mean(N))


    6

Nilai-nilai yang lebih dari 85:


\>N[nonzeros(N\>85)]


    [90,  88,  95,  86]

=====================================================================
* Latihan 2: Data Berkelompok (Tabel Distribusi Frekuensi)
=====================================================================
Soal: Diketahui batas kelas dan frekuensi. Buat tabel, hitung titik tengah,
rata-rata dan simpangan baku, gambar histogram, lalu tambahkan kurva normal.


\>r=10:5:50; v=[3,8,15,22,18,9,4,1];

\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
            10        15         3
            15        20         8
            20        25        15
            25        30        22
            30        35        18
            35        40         9
            40        45         4
            45        50         1

Titik tengah kelas:


\>M=fold(r,[0.5,0.5])


    [12.5,  17.5,  22.5,  27.5,  32.5,  37.5,  42.5,  47.5]

Rata-rata dan simpangan baku data berkelompok:


\>{m,d}=meandev(M,v); m, d,


    28.25
    7.50948766983

Histogram dan kurva normal (lebar kelas = 5):


\>plot2d(r,v,a=5,b=55,c=0,d=25,bar=1,style="\\/"):


![images/Latihan_EMT4Statistika%20(1)-002.png](images/Latihan_EMT4Statistika%20(1)-002.png)

\>plot2d("qnormal(x,m,d)\*sum(v)\*5",xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/Latihan_EMT4Statistika%20(1)-003.png](images/Latihan_EMT4Statistika%20(1)-003.png)

=====================================================================
* Latihan 3: Distribusi Peluang
=====================================================================
3a. Normal: X ~ N(50,8^2). Hitung P(X&lt;40), P(42&lt;X&lt;60), dan nilai x dengan P(X&lt;x)=0.95.


\>normaldis(40,50,8)


    0.105649773667

\>normaldis(60,50,8)-normaldis(42,50,8)


    0.735694972402

\>invnormaldis(0.95,50,8)


    63.1588290156

Gambar kurva dan arsir daerah 42&lt;X&lt;60:


\>plot2d("qnormal(x,50,8)",20,80); plot2d("qnormal(x,50,8)",a=42,b=60,\>add,\>filled):


![images/Latihan_EMT4Statistika%20(1)-004.png](images/Latihan_EMT4Statistika%20(1)-004.png)

Cek dengan integral numerik:


\>gauss("qnormal(x,50,8)",42,60)


    0.735694972402

3b. Binomial: n=20, p=0.3. Hitung P(X&lt;=8), P(X=6), dan gambar distribusinya.


\>bindis(8,20,0.3)


    0.886668537123

\>bin(20,6)\*0.3^6\*0.7^14


    0.191638982753

\>n=20; p=0.3; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   textbox(["Binomial n=20, p=0.3"]):


![images/Latihan_EMT4Statistika%20(1)-005.png](images/Latihan_EMT4Statistika%20(1)-005.png)

Nilai k terkecil dengan P(X&lt;=k)&gt;=0.9:


\>invbindis(0.9,20,0.3)


    8.20393990331

3c. Chi-kuadrat: gambar kerapatan chi-kuadrat dengan derajat bebas 2,4,6,8,10


\>plot2d("qchidis(x,(2:2:10)')",0,25):


![images/Latihan_EMT4Statistika%20(1)-006.png](images/Latihan_EMT4Statistika%20(1)-006.png)

\>chidis(5,4), integrate("qchidis(x,4)",0,5)


    0.712702504816
    0.712702504816

3d. Eksponensial dengan parameter 2: simulasi 1000 data dan bandingkan dengan teori.


\>x=randexponential(1,1000,2); mean(x), dev(x)


    1.9661180714
    2.00958363141

\>plot2d(x,\>distribution); 

\>plot2d("qexponential(x,2)",0,10,\>add):


    Function qexponential not found.
    Try list ... to find functions!
    Error in expression: qexponential(x,2)
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

=====================================================================
* Latihan 4: Simulasi dan Distribusi Sampel
=====================================================================
4a. Normal baku: 1000 data, histogram dan kurva teori.


\>p=normal(1,1000); plot2d(p,distribution=20,style="\\/"); plot2d("qnormal(x,0,1)",add=1):


![images/Latihan_EMT4Statistika%20(1)-007.png](images/Latihan_EMT4Statistika%20(1)-007.png)

4b. Lempar dadu 6000 kali, frekuensi tiap sisi.


\>k=intrandom(1,6000,6); getmultiplicities(1:6,k)


    [1033,  976,  1002,  982,  958,  1049]

\>columnsplot(getmultiplicities(1:6,k)); ygrid(1000,color=red):


![images/Latihan_EMT4Statistika%20(1)-008.png](images/Latihan_EMT4Statistika%20(1)-008.png)

4c. Pengambilan sampel: rata-rata 10 data normal baku. Simpangan bakunya
mendekati 1/sqrt(10) (teorema limit pusat).


\>M=normal(10000,10); dev(mean(M)'), 1/sqrt(10)


    0.31448870309
    0.316227766017

\>plot2d(mean(M)',\>distribution):


![images/Latihan_EMT4Statistika%20(1)-009.png](images/Latihan_EMT4Statistika%20(1)-009.png)

=====================================================================
* Latihan 5: Plot Data
=====================================================================
Data persentase suara 5 partai (dalam %) pada 4 periode.


\>P:=["A","B","C","D","E"]; Y:=[2005,2010,2015,2020];

\>D:=[30,25,20,15,10; 28,26,19,17,10; 27,25,22,16,10; 25,27,21,17,10];

\>writetable(D,labc=P,labr=Y,wc=6)


               A     B     C     D     E
      2005    30    25    20    15    10
      2010    28    26    19    17    10
      2015    27    25    22    16    10
      2020    25    27    21    17    10

\>CP:=[red,blue,green,yellow,gray];


Diagram batang periode terakhir:


\>columnsplot(D[4],P,color=CP):


![images/Latihan_EMT4Statistika%20(1)-010.png](images/Latihan_EMT4Statistika%20(1)-010.png)

Diagram lingkaran periode terakhir:


\>piechart(D[4],color=CP,lab=P):


![images/Latihan_EMT4Statistika%20(1)-011.png](images/Latihan_EMT4Statistika%20(1)-011.png)

Diagram garis partai A dan B dari waktu ke waktu:


\>statplot(Y,D[,1]','b'):


    Syntax error in expression, or unfinished expression!
    Error in:
    statplot(Y,D[,1]','b'): ...
                      ^

\>plot2d(Y,D[,1]'|D[,2]',\>points); 


    Matrices must fit for plotarea!
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        if auto then plotarea(xx,yy); endif;

Diagram batang 3D untuk seluruh tabel:


\>columnsplot3d(D,scols=P,srows=Y,angle=30Â°,ccols=CP):


    Variable Â not found!
    Error in degree
    Error in:
    columnsplot3d(D,scols=P,srows=Y,angle=30Â°,ccols=CP): ...
                                              ^

Plot mosaik:


\>shrinkwindow(\>smaller); mosaicplot(D',srows=Y,scols=P,color=CP,style="#"); shrinkwindow():


![images/Latihan_EMT4Statistika%20(1)-012.png](images/Latihan_EMT4Statistika%20(1)-012.png)

Diagram bintang:


\>starplot(D[4],lab=P,\>rays):


![images/Latihan_EMT4Statistika%20(1)-013.png](images/Latihan_EMT4Statistika%20(1)-013.png)

=====================================================================
* Latihan 6: Regresi dan Korelasi
=====================================================================
Soal: Data jam belajar (x) dan nilai (y).


\>x=[1,2,3,4,5,6,7,8,9,10]; y=[45,50,55,53,62,68,70,72,80,85];

\>writetable(x'|y',labc=["x","y"])


             x         y
             1        45
             2        50
             3        55
             4        53
             5        62
             6        68
             7        70
             8        72
             9        80
            10        85

Regresi linear dan kuadrat:


\>p1=polyfit(x,y,1)


    [40.2667,  4.31515]

\>p2=polyfit(x,y,2)


    [42.2667,  3.31515,  0.0909091]

Prediksi nilai untuk 12 jam belajar:


\>evalpoly(12,p1), evalpoly(12,p2)


    92.0484848485
    95.1393939394

Grafik data dan kedua kurva regresi:


\>statplot(x,y,"b",xl="Regresi"); ...  
\>     plot2d("evalpoly(x,p1)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,p2)",\>add,color=red,style="--"):


![images/Latihan_EMT4Statistika%20(1)-014.png](images/Latihan_EMT4Statistika%20(1)-014.png)

Korelasi Pearson dan Spearman:


\>correl(x,y), rankcorrel(x,y)


    0.987290406786
    0.987878787879

Koefisien determinasi regresi linear:


\>correl(x,y)^2


    0.974742347331

Sisaan (residual) regresi linear dan rata-ratanya:


\>res=y-evalpoly(x,p1); res, mean(res)


    [0.418182,  1.10303,  1.78788,  -4.52727,  0.157576,  1.84242,
    -0.472727,  -2.78788,  0.89697,  1.58182]
    0

=====================================================================
* Latihan 7: Membuat Fungsi Baru
=====================================================================
Soal: Buat fungsi koefisien kemencengan (skewness) momen dan fungsi
koefisien variasi, lalu uji pada data normal dan data eksponensial.


\>function skew2 (x:vector) ...


      m=mean(x); s=dev(x);
      return sum(((x-m)/s)^3)/cols(x);
    endfunction
</pre>
\>function cv (x) := dev(x)/mean(x)

\>skew2(normal(1,1000)), skew2(randexponential(1,1000,2))


    0.0688884553827
    1.80767514429

\>cv(N)


    0.106529411172

Pembanding (skewness Pearson):


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(N), skew1(randexponential(1,1000,2))


    -0.0580644062731
    0.904582364312

=====================================================================
* Latihan 8: Simulasi Monte Carlo
=====================================================================
8a. Jumlah mata dua dadu: simulasi 3600 lemparan dan bandingkan dengan teori.


\>ds=sum(intrandom(3600,2,6))'; fs=getmultiplicities(2:12,ds)


    [98,  212,  300,  385,  511,  578,  516,  413,  287,  206,  94]

\>columnsplot(fs,lab=2:12):


![images/Latihan_EMT4Statistika%20(1)-015.png](images/Latihan_EMT4Statistika%20(1)-015.png)

\>w=[1,2,3,4,5,6,5,4,3,2,1]; teori=w/36\*3600


    [100,  200,  300,  400,  500,  600,  500,  400,  300,  200,  100]

\>plot2d(teori,\>add); plot2d(teori,\>points,\>add):


![images/Latihan_EMT4Statistika%20(1)-016.png](images/Latihan_EMT4Statistika%20(1)-016.png)

8b. Aproksimasi pi dengan titik acak di dalam seperempat lingkaran.


\>n=100000; x=random(1,n); y=random(1,n); 4\*sum(x^2+y^2<=1)/n


    3.14188

8c. Peluang paling sedikit satu angka 6 dalam 4 lemparan dadu.


\>R=sum(intrandom(100000,4,6)==6)'; mean(R\>=1), 1-(5/6)^4


    0.51781
    0.51774691358

=====================================================================
* Latihan 9: Uji Hipotesis
=====================================================================
9a. Uji Chi-kuadrat: apakah dadu seimbang? Hasil 120 lemparan:


\>chitest([18,22,25,15,20,20],dup(20,6)')


    0.715399514344

9b. Uji t satu sampel: H0: mu=50. Sampel berukuran 40.


\>s=50+normal([1,40])\*5; ttest(mean(s),dev(s),40,50)


    0.204368811377

9c. Uji t dua sampel berpasangan/bebas:


\>tcomparedata(normal(1,15),normal(1,15)+1.5)


    0.00123613470815

9d. Uji independensi (tabel kontingensi 2x3):


\>A=[20,30,25;35,20,30]; writetable(A,wc=6,labr=["L","P"],labc=1:3)


               1     2     3
         L    20    30    25
         P    35    20    30

\>tabletest(A)


    0.0512092035052

\>writetable(expectedtable(A),wc=6,dc=1,labr=["L","P"],labc=1:3)


               1     2     3
         L  25.8  23.4  25.8
         P  29.2  26.6  29.2

\>contingency(A)


    0.267646807742

9e. Analisis varians (ANOVA) satu arah untuk tiga kelompok:


\>g1=[12,14,11,13,15,12]; g2=[16,18,15,17,19,16,17]; g3=[11,10,13,12,9,12];

\>mean(g1), mean(g2), mean(g3)


    12.8333333333
    16.8571428571
    11.1666666667

\>varanalysis(g1,g2,g3)


    6.35164160045e-06

9f. Uji non-parametrik untuk dua sampel:


\>a=[56,66,68,49,61,53,45,58,54]; b=[72,81,51,73,69,78,59,67,65,71];

\>mediantest(a,b)


    0.0185217259521

\>ranktest(a,b)


    0.00449033562095

9g. Uji tanda dan Wilcoxon untuk data berpasangan (sebelum dan sesudah):


\>sebelum=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9]; ...  
\>   sesudah=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];

\>signtest(sebelum,sesudah)


    0.0546875

\>wilcoxon(sebelum,sesudah)


    0.0296680599405

=====================================================================
* Latihan 10: Pengindeksan dan Vektor (gaya R)
=====================================================================
Soal: Dari vektor x berikut, ambil elemen ke-1 sampai ke-3, elemen terakhir
kedua, elemen &gt; 5, dan hapus 2 elemen pertama.


\>x=[10.4,5.6,3.1,6.4,21.7];

\>x[1:3], x[-2]


    [10.4,  5.6,  3.1]
    6.4

\>x[nonzeros(x\>5)]


    [10.4,  5.6,  6.4,  21.7]

\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Urutkan dan beri peringkat:


\>sort(x)


    [3.1,  5.6,  6.4,  10.4,  21.7]

\>function rep(x:vector,n:index) := flatten(dup(x,n)); rep(x,2)


