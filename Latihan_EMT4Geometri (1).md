# Jawaban Latihan: Visualisasi dan Perhitungan Geometri dengan EMT
setelah Contoh 1 (lingkaran dalam segitiga), 4 soal. B. Latihan di
akhir dokumen (segi-n beraturan, parabola, segi-4 garis    singgung,
elips, hiperbola), 5 soal. Jalankan baris perintah (diawali tanda &gt;)
satu per satu dengan Enter.


\>load geometry


    Numerical and symbolic geometry.

=====================================================================


# LATIHAN A (setelah Contoh 1)

=====================================================================
Segitiga ABC sama seperti pada Contoh 1.


\>A=[1,0]; B=[0,1]; C=[2,2];


Pusat lingkaran dalam P = titik potong dua garis bagi sudut.


\>l=angleBisector(A,C,B); g=angleBisector(C,A,B);

\>P=lineIntersection(l,g)


    [0.86038,  0.86038]

Jari-jari lingkaran dalam r = jarak P ke sisi AB.


\>r=norm(P-projectToLine(P,lineThrough(A,B)))


    0.509653732104

## A1. Tiga titik singgung lingkaran dalam dengan sisi-sisi segitiga

Titik singgung = proyeksi pusat P pada masing-masing sisi.


\>T1=projectToLine(P,lineThrough(A,B)) // titik singgung pada sisi AB


    [0.5,  0.5]

\>T2=projectToLine(P,lineThrough(B,C)) // titik singgung pada sisi BC


    [0.632456,  1.31623]

\>T3=projectToLine(P,lineThrough(A,C)) // titik singgung pada sisi AC


    [1.31623,  0.632456]

Cek: jarak P ke ketiga titik singgung sama dengan r.


\>norm(P-T1), norm(P-T2), norm(P-T3), r


    0.509653732104
    0.509653732104
    0.509653732104
    0.509653732104

## A2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung

\>setPlotRange(-0.5,2.5,-0.5,2.5); ...  
\>     plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>     plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(A,C,""); ...  
\>     plotCircle(circleWithCenter(P,r),"Lingkaran dalam"); ...  
\>     plotPoint(P,"P"); plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3"); ...  
\>     color(3); plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T3,T1,""); color(1):


![images/Latihan_EMT4Geometri%20(1)-001.png](images/Latihan_EMT4Geometri%20(1)-001.png)

Luas dan keliling segitiga singgung (opsional):


\>areaTriangle(T1,T2,T3), distance(T1,T2)+distance(T2,T3)+distance(T3,T1)


    0.324341649025
    2.62081039613

## A3. Garis bagi sudut ketiga (di B) juga melalui pusat lingkaran

dalam


\>m=angleBisector(A,B,C); // garis bagi <ABC


Cara 1: P memenuhi persamaan garis m (a*x+b*y=c), selisihnya harus 0.


\>m[1]\*P[1]+m[2]\*P[2]-m[3]


    0

Cara 2: titik potong m dengan garis bagi yang lain sama dengan P.


\>lineIntersection(m,l), lineIntersection(m,g), P


    [0.86038,  0.86038]
    [0.86038,  0.86038]
    [0.86038,  0.86038]

Cara 3: jarak P ke ketiga sisi sama (P berjarak sama dari sisi AB dan
BC).


\>norm(P-projectToLine(P,lineThrough(A,B))), norm(P-projectToLine(P,lineThrough(B,C))), ...  
\>     norm(P-projectToLine(P,lineThrough(A,C)))


    0.509653732104
    0.509653732104
    0.509653732104

Gambar ketiga garis bagi sudut yang bertemu di P:


\>setPlotRange(-0.5,2.5,-0.5,2.5); ...  
\>     plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>     plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(A,C,""); ...  
\>     color(5); plotLine(l); plotLine(g); plotLine(m); color(1); ...  
\>     plotPoint(P,"P"):


![images/Latihan_EMT4Geometri%20(1)-002.png](images/Latihan_EMT4Geometri%20(1)-002.png)

## A4. Gambar jari-jari lingkaran dalam Jari-jari digambar dari P ke

titik-titik singgung (tegak lurus sisi).


\>setPlotRange(-0.5,2.5,-0.5,2.5); ...  
\>     plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>     plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(A,C,""); ...  
\>     plotCircle(circleWithCenter(P,r),"Lingkaran dalam"); plotPoint(P,"P"); ...  
\>     color(2); plotSegment(P,T1,"r"); plotSegment(P,T2,"r"); plotSegment(P,T3,"r"); color(1):


![images/Latihan_EMT4Geometri%20(1)-003.png](images/Latihan_EMT4Geometri%20(1)-003.png)

=====================================================================


# LATIHAN B (akhir dokumen)

=====================================================================


## B1. Segi-n beraturan dengan pusat O, n, dan jari-jari lingkaran

luar r Titik sudut = perpotongan lingkaran luar dengan garis-garis
melalui O yang membentuk sudut kelipatan 360/n. n ganjil: satu titik
sudut di atas. n genap: dua titik sudut di kanan dan kiri, lurus
dengan pusat.


\>function ngonVertices (O,n,r) ...


      c=circleWithCenter(O,r);
      if mod(n,2)==1 then t0=pi/2; else t0=0; endif;
      V=zeros(n,2);
      loop 1 to n;
        t=t0+(#-1)*2*pi/n; v=[cos(t),sin(t)];
        gl=lineWithDirection(O,v);
        {P1,P2,f}=lineCircleIntersections(gl,c);
        if scalp(P1-O,v)>0 then V[#]=P1; else V[#]=P2; endif;
      end;
      return V;
    endfunction
</pre>
\>function plotNgon (O,n,r) ...


      V=ngonVertices(O,n,r);
      setPlotRange(O[1]-1.4*r,O[1]+1.4*r,O[2]-1.4*r,O[2]+1.4*r);
      plotCircle(circleWithCenter(O,r),"");
      plotPoint(O,"O");
      loop 1 to n;
        plotPoint(V[#],"");
        plotSegment(V[#],V[mod(#,n)+1],"");
      end;
    endfunction
</pre>
Koordinat titik sudut:


\>ngonVertices([0,0],5,2)


                0             2 
         -1.90211      0.618034 
         -1.17557      -1.61803 
          1.17557      -1.61803 
          1.90211      0.618034 

Gambar segi-3, 4, 5, 6, 7, 8 beraturan (O=(0,0), r=2):


\>aspect(1); plotNgon([0,0],3,2):


![images/Latihan_EMT4Geometri%20(1)-004.png](images/Latihan_EMT4Geometri%20(1)-004.png)

\>plotNgon([0,0],4,2):


![images/Latihan_EMT4Geometri%20(1)-005.png](images/Latihan_EMT4Geometri%20(1)-005.png)

\>plotNgon([0,0],5,2):


![images/Latihan_EMT4Geometri%20(1)-006.png](images/Latihan_EMT4Geometri%20(1)-006.png)

\>plotNgon([0,0],6,2):


![images/Latihan_EMT4Geometri%20(1)-007.png](images/Latihan_EMT4Geometri%20(1)-007.png)

\>plotNgon([0,0],7,2):


![images/Latihan_EMT4Geometri%20(1)-008.png](images/Latihan_EMT4Geometri%20(1)-008.png)

\>plotNgon([0,0],8,2):


![images/Latihan_EMT4Geometri%20(1)-009.png](images/Latihan_EMT4Geometri%20(1)-009.png)

Dengan pusat lain, mis. O=(1,-1), n=9, r=3:


\>plotNgon([1,-1],9,3):


![images/Latihan_EMT4Geometri%20(1)-010.png](images/Latihan_EMT4Geometri%20(1)-010.png)

Cek: semua sisi segi-n sama panjang (contoh n=7).


\>V=ngonVertices([0,0],7,2); distance(V[1],V[2]), distance(V[2],V[3]), distance(V[7],V[1])


    1.73553495647
    1.73553495647
    1.73553495647

## B2. Parabola y=ax^2+bx+c melalui 3 titik Titik: (-2,3), (0,-1),

(3,2). Substitusi ke persamaan menghasilkan SPL.


\>X=[-2,0,3]; Y=[3,-1,2];

\>M=(X^2)'|X'|ones(3,1)


                4            -2             1 
                0             0             1 
                9             3             1 

\>abc=M\\Y'; pa=abc[1], pb=abc[2], pc=abc[3]


    0.6
    -0.8
    -1

Cara simbolik (eksak) dengan Maxima:


\>&solve([4\*a-2\*b+c=3,c=-1,9\*a+3\*b+c=2],[a,b,c])


    
                               3        4
                         [[a = -, b = - -, c = - 1]]
                               5        5
    

Cek ketiga titik terletak pada parabola:


\>pa\*X^2+pb\*X+pc


    [3,  -1,  2]

Gambar parabola dan ketiga titik:


\>aspect(1); plot2d("pa\*x^2+pb\*x+pc",-4,5); plot2d(X,Y,\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-011.png](images/Latihan_EMT4Geometri%20(1)-011.png)

## B3. Segi-4 garis singgung Syarat: keempat garis bagi sudut bertemu

di satu titik. Contoh 1 (segi-4 garis singgung): dibangun dari
garis-garis singgung lingkaran satuan di sudut 0, 100, 190, 290
derajat.


\>function tangen (t) := [cos(t),sin(t),1]; // garis singgung lingkaran satuan di sudut t

\>L1=tangen(0Â°); L2=tangen(100Â°); L3=tangen(190Â°); L4=tangen(290Â°);


    Variable Â not found!
    Error in degree
    Error in:
    L1=tangen(0Â°); L2=tangen(100Â°); L3=tangen(190Â°); L4=tangen( ...
                 ^

\>A1=lineIntersection(L4,L1); B1=lineIntersection(L1,L2); ...  
\>     C1=lineIntersection(L2,L3); D1=lineIntersection(L3,L4);


    Variable or function L4 not found.
    Error in:
    A1=lineIntersection(L4,L1); B1=lineIntersection(L1,L2);   C1=l ...
                          ^

\>A1, B1, C1, D1


    Variable A1 not found!
    Error in:
    A1, B1, C1, D1 ...
      ^

Garis bagi sudut di A, B, C, D:


\>bA=angleBisector(D1,A1,B1); bB=angleBisector(A1,B1,C1); ...  
\>     bC=angleBisector(B1,C1,D1); bD=angleBisector(C1,D1,A1);


    Variable or function D1 not found.
    Error in:
    bA=angleBisector(D1,A1,B1); bB=angleBisector(A1,B1,C1);   bC=a ...
                       ^

Titik potong bA dan bB, lalu cek apakah bC dan bD juga melaluinya:


\>Q=lineIntersection(bA,bB)


    Variable or function bA not found.
    Error in:
    Q=lineIntersection(bA,bB) ...
                         ^

\>bC[1]\*Q[1]+bC[2]\*Q[2]-bC[3], bD[1]\*Q[1]+bD[2]\*Q[2]-bD[3]


    bC is not a variable!
    Error in:
    bC[1]*Q[1]+bC[2]*Q[2]-bC[3], bD[1]*Q[1]+bD[2]*Q[2]-bD[3] ...
         ^

Jarak Q ke keempat sisi (harus sama, yaitu jari-jari lingkaran dalam):


\>norm(Q-projectToLine(Q,lineThrough(A1,B1))), norm(Q-projectToLine(Q,lineThrough(B1,C1))), ...  
\>     norm(Q-projectToLine(Q,lineThrough(C1,D1))), norm(Q-projectToLine(Q,lineThrough(D1,A1)))


    Variable or function Q not found.
    Error in:
    norm(Q-projectToLine(Q,lineThrough(A1,B1))), norm(Q-projectToL ...
                          ^

Karena keempat garis bagi bertemu di Q, segi-4 ini adalah segi-4 garis
singgung. Gambar segi-4 dan lingkaran dalamnya:


\>rr=norm(Q-projectToLine(Q,lineThrough(A1,B1)));


    Variable or function Q not found.
    Error in:
    rr=norm(Q-projectToLine(Q,lineThrough(A1,B1))); ...
                             ^

\>aspect(1); setPlotRange(-2,2,-2,2); ...  
\>     plotPoint(A1,"A"); plotPoint(B1,"B"); plotPoint(C1,"C"); plotPoint(D1,"D"); ...  
\>     plotSegment(A1,B1,""); plotSegment(B1,C1,""); plotSegment(C1,D1,""); plotSegment(D1,A1,""); ...  
\>     color(5); plotLine(bA); plotLine(bB); plotLine(bC); plotLine(bD); color(1); ...  
\>     plotPoint(Q,"Q"); plotCircle(circleWithCenter(Q,rr),"Lingkaran dalam"):


    Variable or function A1 not found.
    Error in:
    ... spect(1); setPlotRange(-2,2,-2,2);   plotPoint(A1,"A"); plotPo ...
                                                         ^

Syarat sisi-sisi berhadapan (Teorema Pitot): AB+CD = BC+DA.


\>distance(A1,B1)+distance(C1,D1), distance(B1,C1)+distance(D1,A1)


    Variable or function A1 not found.
    Error in:
    distance(A1,B1)+distance(C1,D1), distance(B1,C1)+distance(D1,A ...
               ^

Catatan: soal menyebut "hasil kali" sisi berhadapan. Syarat yang benar
untuk segi-4 garis singgung adalah JUMLAH sisi berhadapan sama
(AB+CD=BC+DA). Hasil kali tidak berlaku umum, bandingkan:


\>distance(A1,B1)\*distance(C1,D1), distance(B1,C1)\*distance(D1,A1)


    Variable or function A1 not found.
    Error in:
    distance(A1,B1)*distance(C1,D1), distance(B1,C1)*distance(D1,A ...
               ^

Contoh 2 (bukan segi-4 garis singgung): A=(0,0), B=(4,0), C=(5,3),
D=(0,2)


\>A2=[0,0]; B2=[4,0]; C2=[5,3]; D2=[0,2];

\>cA=angleBisector(D2,A2,B2); cB=angleBisector(A2,B2,C2); ...  
\>     cC=angleBisector(B2,C2,D2); cD=angleBisector(C2,D2,A2);

\>Q2=lineIntersection(cA,cB)


    [2.32456,  2.32456]

\>cC[1]\*Q2[1]+cC[2]\*Q2[2]-cC[3], cD[1]\*Q2[1]+cD[2]\*Q2[2]-cD[3]


    -4.01331605796
    13.6022458337

Hasilnya tidak nol, sehingga garis bagi tidak bertemu di satu titik.


\>distance(A2,B2)+distance(C2,D2), distance(B2,C2)+distance(D2,A2)


    9.09901951359
    5.16227766017

Jumlah sisi berhadapan tidak sama, konsisten dengan hasil di atas.


\>aspect(1); setPlotRange(-1,6,-1,4); ...  
\>     plotPoint(A2,"A"); plotPoint(B2,"B"); plotPoint(C2,"C"); plotPoint(D2,"D"); ...  
\>     plotSegment(A2,B2,""); plotSegment(B2,C2,""); plotSegment(C2,D2,""); plotSegment(D2,A2,""); ...  
\>     color(5); plotLine(cA); plotLine(cB); plotLine(cC); plotLine(cD); color(1):


![images/Latihan_EMT4Geometri%20(1)-012.png](images/Latihan_EMT4Geometri%20(1)-012.png)

## B4. Elips dengan fokus P dan Q Elips = {X : |XP|+|XQ| = s} dengan s

&gt; |PQ|.


\>Pf=[-2,1]; Qf=[3,-1]; S=8; d=distance(Pf,Qf)


    5.38516480713

\>function de(x,y) := sqrt((x-Pf[1])^2+(y-Pf[2])^2)+sqrt((x-Qf[1])^2+(y-Qf[2])^2)


Kurva level de(x,y)=S:


\>aspect(1); plot2d("de(x,y)",r=6,level=S,n=200); ...  
\>     plot2d([Pf[1],Qf[1]],[Pf[2],Qf[2]],\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-013.png](images/Latihan_EMT4Geometri%20(1)-013.png)

Beberapa elips dengan fokus sama (S=6,7,8,9):


\>plot2d("de(x,y)",r=7,level=[6,7,8,9],n=200); ...  
\>     plot2d([Pf[1],Qf[1]],[Pf[2],Qf[2]],\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-014.png](images/Latihan_EMT4Geometri%20(1)-014.png)

Konstruksi dengan geometri: titik elips = perpotongan lingkaran pusat
P jari-jari t dan lingkaran pusat Q jari-jari S-t.


\>t=linspace((S-d)/2+0.001,(S+d)/2-0.001,60); X=[]; Y=[];

\>loop 1 to cols(t); ...  
\>     {R1,R2,f}=circleCircleIntersections(circleWithCenter(Pf,t[#]),circleWithCenter(Qf,S-t[#])); ...  
\>     X=X|R1[1]|R2[1]; Y=Y|R1[2]|R2[2]; ...  
\>   end;

\>aspect(1); plot2d(X,Y,\>points,r=6); plot2d([Pf[1],Qf[1]],[Pf[2],Qf[2]],\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-015.png](images/Latihan_EMT4Geometri%20(1)-015.png)

Cek: untuk titik hasil konstruksi, jumlah jaraknya ke P dan Q sama
dengan S.


\>de(X[1],Y[1]), de(X[50],Y[50]), de(X[100],Y[100])


    8
    8
    8

## B5. Hiperbola dengan fokus P dan Q Hiperbola = {X : | |XP|-|XQ| | =

k} dengan 0 &lt; k &lt; |PQ|.


\>k=3;

\>function dh(x,y) := abs(sqrt((x-Pf[1])^2+(y-Pf[2])^2)-sqrt((x-Qf[1])^2+(y-Qf[2])^2))

\>aspect(1); plot2d("dh(x,y)",r=8,level=k,n=300); ...  
\>     plot2d([Pf[1],Qf[1]],[Pf[2],Qf[2]],\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-016.png](images/Latihan_EMT4Geometri%20(1)-016.png)

Beberapa hiperbola dengan fokus sama (k=1,2,3,4,5):


\>plot2d("dh(x,y)",r=8,level=1:5,n=300); ...  
\>     plot2d([Pf[1],Qf[1]],[Pf[2],Qf[2]],\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-017.png](images/Latihan_EMT4Geometri%20(1)-017.png)

Konstruksi dengan geometri: lingkaran pusat P jari-jari t dan
lingkaran pusat Q jari-jari t+k (cabang dekat P), dan sebaliknya.


\>t=linspace((d-k)/2+0.001,10,80); X1=[]; Y1=[]; X2=[]; Y2=[];

\>loop 1 to cols(t); ...  
\>     {R1,R2,f}=circleCircleIntersections(circleWithCenter(Pf,t[#]),circleWithCenter(Qf,t[#]+k)); ...  
\>     X1=X1|R1[1]|R2[1]; Y1=Y1|R1[2]|R2[2]; ...  
\>     {R3,R4,f}=circleCircleIntersections(circleWithCenter(Pf,t[#]+k),circleWithCenter(Qf,t[#])); ...  
\>     X2=X2|R3[1]|R4[1]; Y2=Y2|R3[2]|R4[2]; ...  
\>   end;

\>aspect(1); plot2d(X1|X2,Y1|Y2,\>points,r=8); ...  
\>     plot2d([Pf[1],Qf[1]],[Pf[2],Qf[2]],\>points,\>add,style="o#"):


![images/Latihan_EMT4Geometri%20(1)-018.png](images/Latihan_EMT4Geometri%20(1)-018.png)

Cek: selisih jarak titik hasil konstruksi ke P dan Q sama dengan k.


\>dh(X1[1],Y1[1]), dh(X2[10],Y2[10]), dh(X1[100],Y1[100])


    3
    3
    3

