# Jawaban Latihan: Kalkulus dengan EMT
Fungsi, 2. Limit, 3. Turunan, 4. Integral dan Aplikasinya. Jalankan
baris perintah (diawali tanda &gt;) satu per satu dengan Enter.


=====================================================================


# LATIHAN 1: FUNGSI

=====================================================================
Dipilih 6 fungsi dengan jenis berbeda: (a) polinomial, (b) rasional,
(c) trigonometri, (d) eksponensial, (e) logaritma, (f) fungsi bagian
(piecewise).


\>function fp(x) := x^3-3\*x+1

\>function fr(x) := (x^2-1)/(x^2+1)

\>function ft(x) := sin(2\*x)+cos(x)

\>function fe(x) := exp(-x^2)

\>function fl(x) := log(x^2+1)

\>function map fs(x) ...  
\>  
<pre class="udf">      if x>=1 then return x^2
      else if x>=0 then return x
      else return -x
      endif;
    endfunction
</pre>
Nilai untuk satu titik:


\>fp(2), fr(3), ft(pi/4), fe(1), fl(2), fs(2)


    3
    0.8
    1.70710678119
    0.367879441171
    1.60943791243
    4

Nilai untuk vektor:


\>v=-2:2; fp(v), fr(v), ft(v), fe(v), fl(v), fs(v)


    [-1,  3,  1,  -1,  3]
    [0.6,  0,  -1,  0,  0.6]
    [0.340656,  -0.368995,  1,  1.4496,  -1.17295]
    [0.0183156,  0.367879,  1,  0.367879,  0.0183156]
    [1.60944,  0.693147,  0,  0.693147,  1.60944]
    [2,  1,  0,  1,  4]

Grafik masing-masing fungsi:


\>aspect(1.5); plot2d("fp(x)",-3,3):


![images/Latihan_EMT4Kalkulus%20(1)-001.png](images/Latihan_EMT4Kalkulus%20(1)-001.png)

\>plot2d("fr(x)",-5,5):


![images/Latihan_EMT4Kalkulus%20(1)-002.png](images/Latihan_EMT4Kalkulus%20(1)-002.png)

\>plot2d("ft(x)",-2\*pi,2\*pi):


![images/Latihan_EMT4Kalkulus%20(1)-003.png](images/Latihan_EMT4Kalkulus%20(1)-003.png)

\>plot2d("fe(x)",-3,3):


![images/Latihan_EMT4Kalkulus%20(1)-004.png](images/Latihan_EMT4Kalkulus%20(1)-004.png)

\>plot2d("fl(x)",-4,4):


![images/Latihan_EMT4Kalkulus%20(1)-005.png](images/Latihan_EMT4Kalkulus%20(1)-005.png)

\>plot2d("fs(x)",-3,3):


![images/Latihan_EMT4Kalkulus%20(1)-006.png](images/Latihan_EMT4Kalkulus%20(1)-006.png)

Semua fungsi dalam satu bidang koordinat:


\>plot2d(["fp(x)","fr(x)","ft(x)","fe(x)","fl(x)"],-2,2,color=[blue,red,green,black,orange]):


![images/Latihan_EMT4Kalkulus%20(1)-007.png](images/Latihan_EMT4Kalkulus%20(1)-007.png)

Komposisi dua fungsi:


\>function k1(x) := ft(fe(x))

\>function k2(x) := fe(ft(x))

\>function k3(x) := fp(fl(x))

\>function k4(x) := fl(fp(x))

\>function k5(x) := fr(ft(x))

\>k1(1), k2(1), k3(1), k4(1), k5(1)


    1.60424200035
    0.122292521738
    -0.746416889691
    0.69314718056
    0.355117337478

\>k1(-2:2)


    [1.03646,  1.60424,  1.4496,  1.60424,  1.03646]

Grafik komposisi fâˆ˜g dan gâˆ˜f dalam satu bidang:


\>plot2d(["k1(x)","k2(x)"],-3,3,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-008.png](images/Latihan_EMT4Kalkulus%20(1)-008.png)

\>plot2d(["k3(x)","k4(x)"],-2,2,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-009.png](images/Latihan_EMT4Kalkulus%20(1)-009.png)

\>plot2d(["ft(x)","fe(x)","k1(x)"],-3,3,color=[green,black,blue]):


![images/Latihan_EMT4Kalkulus%20(1)-010.png](images/Latihan_EMT4Kalkulus%20(1)-010.png)

Fungsi simbolik dan komposisinya:


\>function s1(x) &= x^2+1


    
                                     2
                                    x  + 1
    

\>function s2(x) &= sqrt(x)


    
                                   sqrt(x)
    

\>function s3(x) &= s2(s1(x)); $s3(x)


$$\sqrt{x^2+1}$$\>function s4(x) &= s1(s2(x)); $s4(x)


$$x+1$$\>plot2d(["s3(x)","s4(x)"],0,4,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-013.png](images/Latihan_EMT4Kalkulus%20(1)-013.png)

## Fungsi dua variabel

\>function f2a(x,y) := x^2+y^2

\>function f2b(x,y) := sin(x)\*cos(y)

\>function f2c(x,y) := x\*y/(1+x^2+y^2)

\>function f2d(x,y) := exp(-(x^2+y^2))

\>function f2e(x,y) := log(1+x^2+y^2)


Nilai di satu titik dan di grid:


\>f2a(1,2), f2b(pi/2,0), f2c(1,1), f2d(0,0), f2e(1,1)


    5
    1
    0.333333333333
    1
    1.09861228867

\>x=-1:1; y=x'; f2a(x,y)


                2             1             2 
                1             0             1 
                2             1             2 

Komposisi: fungsi satu variabel dengan fungsi dua variabel


\>function kk1(x,y) := fe(f2c(x,y))

\>function kk2(x,y) := fp(f2b(x,y))

\>function kk3(x,y) := f2a(fp(x),fe(y))

\>kk1(1,1), kk2(1,2), kk3(1,1)


    0.894839316814
    2.0075869408
    1.13533528324

Grafik:


\>plot3d("f2a(x,y)",r=2,\>hue,angle=40Â°):


    Variable Â not found!
    Error in degree
    Error in:
    plot3d("f2a(x,y)",r=2,&gt;hue,angle=40Â°): ...
                                         ^

\>plot3d("f2b(x,y)",r=pi,\>hue,n=60):


![images/Latihan_EMT4Kalkulus%20(1)-014.png](images/Latihan_EMT4Kalkulus%20(1)-014.png)

\>plot3d("f2c(x,y)",r=3,\>hue):


![images/Latihan_EMT4Kalkulus%20(1)-015.png](images/Latihan_EMT4Kalkulus%20(1)-015.png)

\>plot3d("f2d(x,y)",r=2,\>hue):


![images/Latihan_EMT4Kalkulus%20(1)-016.png](images/Latihan_EMT4Kalkulus%20(1)-016.png)

\>plot3d("f2e(x,y)",r=3,\>hue):


![images/Latihan_EMT4Kalkulus%20(1)-017.png](images/Latihan_EMT4Kalkulus%20(1)-017.png)

\>plot3d("kk1(x,y)",r=3,\>hue):


![images/Latihan_EMT4Kalkulus%20(1)-018.png](images/Latihan_EMT4Kalkulus%20(1)-018.png)

\>plot3d("kk2(x,y)",r=pi,\>hue,n=60):


![images/Latihan_EMT4Kalkulus%20(1)-019.png](images/Latihan_EMT4Kalkulus%20(1)-019.png)

Kontur fungsi dua variabel:


\>plot2d("f2c(x,y)",r=3,level=-0.4:0.1:0.4,n=100):


![images/Latihan_EMT4Kalkulus%20(1)-020.png](images/Latihan_EMT4Kalkulus%20(1)-020.png)

=====================================================================


# LATIHAN 2: LIMIT

=====================================================================
Lima (lebih) fungsi berbeda jenis. Setiap limit dihitung di suatu
titik dan di tak hingga, lalu dikonfirmasi dengan grafik.


## (1) Rasional (bentuk 0/0): f(x)=(x^2-4)/(x-2)

\>$showev('limit((x^2-4)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$\>$showev('limit((x^2-4)/(x-2),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{x^2-4}{x-2}}=\infty $$\>aspect(1.5); plot2d("(x^2-4)/(x-2)",0,4); plot2d(2,4,\>points,style="ow",\>add):


![images/Latihan_EMT4Kalkulus%20(1)-023.png](images/Latihan_EMT4Kalkulus%20(1)-023.png)

## (2) Trigonometri: f(x)=sin(3x)/x

\>$showev('limit(sin(3\*x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin \left(3\,x\right)}{x}}=3$$\>$showev('limit(sin(3\*x)/x,x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sin \left(3\,x\right)}{x}}=0$$\>plot2d("sin(3\*x)/x",-pi,pi); plot2d(0,3,\>points,style="ow",\>add):


![images/Latihan_EMT4Kalkulus%20(1)-026.png](images/Latihan_EMT4Kalkulus%20(1)-026.png)

## (3) Eksponensial: f(x)=(1+2/x)^x

\>$showev('limit((1+2/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>$showev('limit((1+2/x)^x,x,minf))


$$\lim_{x\rightarrow  -\infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>plot2d("(1+2/x)^x",1,1000); plot2d("exp(2)",1,1000,\>add,color=red):


![images/Latihan_EMT4Kalkulus%20(1)-029.png](images/Latihan_EMT4Kalkulus%20(1)-029.png)

## (4) Rasional di tak hingga: f(x)=(3x^2+2x)/(x^2+1)

\>$showev('limit((3\*x^2+2\*x)/(x^2+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+2\,x}{x^2+1}}=3$$\>$showev('limit((3\*x^2+2\*x)/(x^2+1),x,minf))


$$\lim_{x\rightarrow  -\infty }{\frac{3\,x^2+2\,x}{x^2+1}}=3$$\>plot2d("(3\*x^2+2\*x)/(x^2+1)",-50,50); plot2d("3",-50,50,\>add,color=red):


![images/Latihan_EMT4Kalkulus%20(1)-032.png](images/Latihan_EMT4Kalkulus%20(1)-032.png)

## (5) Eksponensial: f(x)=(e^x-1)/x

\>$showev('limit((E^x-1)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{e^{x}-1}{x}}=1$$\>$showev('limit((E^x-1)/x,x,inf))


$$\lim_{x\rightarrow \infty }{\frac{e^{x}-1}{x}}=\infty $$\>$showev('limit((E^x-1)/x,x,minf))


$$\lim_{x\rightarrow  -\infty }{\frac{e^{x}-1}{x}}=0$$\>plot2d("(exp(x)-1)/x",-3,3); plot2d(0,1,\>points,style="ow",\>add):


![images/Latihan_EMT4Kalkulus%20(1)-036.png](images/Latihan_EMT4Kalkulus%20(1)-036.png)

## (6) Limit sepihak: f(x)=1/x dan f(x)=abs(x)/x

\>$showev('limit(1/x,x,0,plus))


$$\lim_{x\downarrow 0}{\frac{1}{x}}=\infty $$\>$showev('limit(1/x,x,0,minus))


$$\lim_{x\uparrow 0}{\frac{1}{x}}= -\infty $$\>$showev('limit(abs(x)/x,x,0,plus))


$$\lim_{x\downarrow 0}{\frac{\left| x\right| }{x}}=1$$\>$showev('limit(abs(x)/x,x,0,minus))


$$\lim_{x\uparrow 0}{\frac{\left| x\right| }{x}}=-1$$\>$showev('limit(abs(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| }{x}}={\it und}$$\>plot2d("abs(x)/x",-2,2):


![images/Latihan_EMT4Kalkulus%20(1)-042.png](images/Latihan_EMT4Kalkulus%20(1)-042.png)

## (7) Akar: f(x)=sqrt(x^2+x)-x

\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$\>plot2d("sqrt(x^2+x)-x",1,200); plot2d("0.5",1,200,\>add,color=red):


![images/Latihan_EMT4Kalkulus%20(1)-044.png](images/Latihan_EMT4Kalkulus%20(1)-044.png)

## (8) Logaritma: f(x)=x*log(x) di 0 dari kanan

\>$showev('limit(x\*log(x),x,0,plus))


$$\lim_{x\downarrow 0}{x\,\log x}=0$$\>plot2d("x\*log(x)",0.001,2); plot2d(0,0,\>points,style="ow",\>add):


![images/Latihan_EMT4Kalkulus%20(1)-046.png](images/Latihan_EMT4Kalkulus%20(1)-046.png)

Konfirmasi numerik (mendekati titik limit):


\>h=10^-(1:6); (sin(3\*h)/h)


    [2.9552,  2.99955,  3,  3,  3,  3]

\>x=10^(1:6); (1+2/x)^x


    [6.19174,  7.24465,  7.37431,  7.38758,  7.38891,  7.38904]

=====================================================================


# LATIHAN 3: TURUNAN FUNGSI

=====================================================================
Untuk tiap fungsi: (A) definisi (limit), (B) perintah diff, (C)
langkah manual dengan Maxima. Lalu grafik f dan f'.


## Fungsi 1: f(x)=x^3-2x

\>function u1(x) &= x^3-2\*x


    
                                    3
                                   x  - 2 x
    

(A) definisi


\>function d1(x) &= limit((u1(x+h)-u1(x))/h,h,0); $'d1(x)=d1(x)


$${\it d_1}\left(x\right)=3\,x^2-2$$(B) diff


\>function e1(x) &= diff(u1(x),x); $'e1(x)=e1(x)


$${\it e_1}\left(x\right)=3\,x^2-2$$(C) langkah manual


\>p &= expand(u1(x+h)-u1(x)); $p


$$3\,h\,x^2+3\,h^2\,x+h^3-2\,h$$\>q &= ratsimp(p/h); $q


$$3\,x^2+3\,h\,x+h^2-2$$\>$limit(q,h,0)


$$3\,x^2-2$$\>plot2d(["u1(x)","d1(x)"],-3,3,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-052.png](images/Latihan_EMT4Kalkulus%20(1)-052.png)

\>diff("u1",2), e1(2)


    10
    10

## Fungsi 2: f(x)=x*sin(x)

\>function u2(x) &= x\*sin(x)


    
                                   x sin(x)
    

\>function d2(x) &= limit((u2(x+h)-u2(x))/h,h,0); $'d2(x)=d2(x)


$${\it d_2}\left(x\right)=\sin x+x\,\cos x$$\>function e2(x) &= diff(u2(x),x); $'e2(x)=e2(x)


$${\it e_2}\left(x\right)=\sin x+x\,\cos x$$\>p &= trigexpand(u2(x+h)-u2(x)); $p


$$\left(x+h\right)\,\left(\cos h\,\sin x+\sin h\,\cos x\right)-x\,
 \sin x$$\>q &= ratsimp(p/h); $q


$$\frac{\left(\left(\cos h-1\right)\,x+h\,\cos h\right)\,\sin x+
 \left(\sin h\,x+h\,\sin h\right)\,\cos x}{h}$$\>$limit(q,h,0)


$$\sin x+x\,\cos x$$\>plot2d(["u2(x)","d2(x)"],-2\*pi,2\*pi,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-058.png](images/Latihan_EMT4Kalkulus%20(1)-058.png)

\>diff("u2",1), e2(1)


    1.38177329068
    1.38177329068

## Fungsi 3: f(x)=(x+1)/(x-1)

\>function u3(x) &= (x+1)/(x-1)


    
                                    x + 1
                                    -----
                                    x - 1
    

\>function d3(x) &= limit((u3(x+h)-u3(x))/h,h,0); $'d3(x)=d3(x)


$${\it d_3}\left(x\right)=-\frac{2}{x^2-2\,x+1}$$\>function e3(x) &= diff(u3(x),x); $'e3(x)=e3(x)


$${\it e_3}\left(x\right)=\frac{1}{x-1}-\frac{x+1}{\left(x-1\right)^2
 }$$\>p &= ratsimp(u3(x+h)-u3(x)); $p


$$-\frac{2\,h}{x^2+\left(h-2\right)\,x-h+1}$$\>q &= ratsimp(p/h); $q


$$-\frac{2}{x^2+\left(h-2\right)\,x-h+1}$$\>$limit(q,h,0)


$$-\frac{2}{x^2-2\,x+1}$$\>plot2d(["u3(x)","d3(x)"],1.2,5,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-064.png](images/Latihan_EMT4Kalkulus%20(1)-064.png)

\>diff("u3",2), e3(2)


    -2
    -2

## Fungsi 4: f(x)=exp(2x)

\>function u4(x) &= exp(2\*x)


    
                                      2 x
                                     E
    

\>function d4(x) &= limit((u4(x+h)-u4(x))/h,h,0); $'d4(x)=d4(x)


    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is 2*x an integer?
    
    Use assume!
    Error in:
    function d4(x) &amp;= limit((u4(x+h)-u4(x))/h,h,0); $'d4(x)=d4(x) ...
                                                   ^

\>function e4(x) &= diff(u4(x),x); $'e4(x)=e4(x)


$${\it e_4}\left(x\right)=2\,e^{2\,x}$$\>p &= factor(u4(x+h)-u4(x)); $p


$$\left(e^{h}-1\right)\,\left(e^{h}+1\right)\,e^{2\,x}$$\>$limit(factor((u4(x+h)-u4(x))/h),h,0)


    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Answering "Is 2*x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is 2*x an integer?
    
    Use assume!
    Error in:
    $limit(factor((u4(x+h)-u4(x))/h),h,0) ...
                                         ^

\>plot2d(["u4(x)","d4(x)"],-2,1,color=[blue,red]):


    Function d4 not found.
    Try list ... to find functions!
    Error in expression: d4(x)
    %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

\>diff("u4",0.5), e4(0.5)


    5.43656365692
    5.43656365692

## Fungsi 5: f(x)=log(x)*x^2

\>&assume(x\>0);

\>function u5(x) &= log(x)\*x^2


    
                                   2
                                  x  log(x)
    

\>function d5(x) &= limit((u5(x+h)-u5(x))/h,h,0); $'d5(x)=d5(x)


$${\it d_5}\left(x\right)=2\,x\,\log x+x$$\>function e5(x) &= diff(u5(x),x); $'e5(x)=e5(x)


$${\it e_5}\left(x\right)=2\,x\,\log x+x$$\>p &= expand(u5(x+h)-u5(x)); $p


$$x^2\,\log \left(x+h\right)+2\,h\,x\,\log \left(x+h\right)+h^2\,
 \log \left(x+h\right)-x^2\,\log x$$\>$limit(p/h,h,0)


$$2\,x\,\log x+x$$\>plot2d(["u5(x)","d5(x)"],0.1,3,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-071.png](images/Latihan_EMT4Kalkulus%20(1)-071.png)

\>diff("u5",2), e5(2)


    4.77258872224
    4.77258872224

## Fungsi 6: f(x)=sqrt(x)

\>function u6(x) &= sqrt(x)


    
                                   sqrt(x)
    

\>function d6(x) &= limit((u6(x+h)-u6(x))/h,h,0); $'d6(x)=d6(x)


$${\it d_6}\left(x\right)=\frac{1}{2\,\sqrt{x}}$$\>function e6(x) &= diff(u6(x),x); $'e6(x)=e6(x)


$${\it e_6}\left(x\right)=\frac{1}{2\,\sqrt{x}}$$\>p &= ratsimp(((sqrt(x+h)-sqrt(x))\*(sqrt(x+h)+sqrt(x)))/h); $p


$$1$$(hasil kali sekawan: pembilang menjadi h, sehingga p =
1/(sqrt(x+h)+sqrt(x)))


\>$limit(1/(sqrt(x+h)+sqrt(x)),h,0)


$$\frac{1}{2\,\sqrt{x}}$$\>plot2d(["u6(x)","d6(x)"],0.05,4,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-076.png](images/Latihan_EMT4Kalkulus%20(1)-076.png)

\>diff("u6",4), e6(4)


    0.25
    0.25

Titik puncak/ekstrim: akar f'(x)=0 untuk f(x)=x^3-2x


\>xp=solve("e1(x)",1), u1(xp)


    0.816496580928
    -1.0886621079

\>plot2d(["u1(x)","e1(x)"],-2,2,color=[blue,red]); plot2d(xp,u1(xp),\>points,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-077.png](images/Latihan_EMT4Kalkulus%20(1)-077.png)

=====================================================================


# LATIHAN 4: INTEGRAL DAN APLIKASINYA

=====================================================================


## 4a. Anti turunan dan integral tentu (5 fungsi)

\>function a1(x) &= x^3-2\*x+1


    
                                  3
                                 x  - 2 x + 1
    

\>function a2(x) &= sin(x)^2


    
                                      2
                                   sin (x)
    

\>function a3(x) &= x\*exp(x)


    
                                        x
                                     x E
    

\>function a4(x) &= 1/(x^2+4)


    
                                      1
                                    ------
                                     2
                                    x  + 4
    

\>function a5(x) &= log(x)


    
                                    log(x)
    

\>$showev('integrate(a1(x),x))


$$\int {x^3-2\,x+1}{\;dx}=\frac{x^4}{4}-x^2+x$$\>$showev('integrate(a1(x),x,0,2))


$$\int_{0}^{2}{x^3-2\,x+1\;dx}=2$$\>$showev('integrate(a2(x),x))


$$\int {\sin ^2x}{\;dx}=\frac{x-\frac{\sin \left(2\,x\right)}{2}}{2}$$\>$showev('integrate(a2(x),x,0,pi))


$$\int_{0}^{\pi}{\sin ^2x\;dx}=\frac{\pi}{2}$$\>$showev('integrate(a3(x),x))


$$\int {x\,e^{x}}{\;dx}=\left(x-1\right)\,e^{x}$$\>$showev('integrate(a3(x),x,0,1))


$$\int_{0}^{1}{x\,e^{x}\;dx}=1$$\>$showev('integrate(a4(x),x))


$$\int {\frac{1}{x^2+4}}{\;dx}=\frac{\arctan \left(\frac{x}{2}\right)
 }{2}$$\>$showev('integrate(a4(x),x,0,2))


$$\int_{0}^{2}{\frac{1}{x^2+4}\;dx}=\frac{\pi}{8}$$\>$showev('integrate(a5(x),x))


$$\int {\log x}{\;dx}=x\,\log x-x$$\>$showev('integrate(a5(x),x,1,E))


$$\int_{1}^{e}{\log x\;dx}=1$$Pembanding numerik:


\>integrate("x^3-2\*x+1",0,2), integrate("sin(x)^2",0,pi), integrate("x\*exp(x)",0,1)


    2
    1.57079632679
    1

\>integrate("1/(x^2+4)",0,2), integrate("log(x)",1,E)


    0.392699081699
    1

Grafik fungsi dan daerah integrasi (contoh a2 pada [0,pi]):


\>function fa(x) := sin(x)^2

\>plot2d("fa(x)",-0.5,pi+0.5); ...  
\>   x=linspace(0,pi,200); xi=flipx(x); ...  
\>   plot2d(x|xi,fa(x)|0\*xi,\>filled,style="/",fillcolor=1,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-088.png](images/Latihan_EMT4Kalkulus%20(1)-088.png)

Contoh a3 pada [0,1]:


\>function fb(x) := x\*exp(x)

\>plot2d("fb(x)",-0.5,1.5); ...  
\>   x=linspace(0,1,200); xi=flipx(x); ...  
\>   plot2d(x|xi,fb(x)|0\*xi,\>filled,style="/",fillcolor=1,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-089.png](images/Latihan_EMT4Kalkulus%20(1)-089.png)

Contoh a4 pada [0,2]:


\>function fc(x) := 1/(x^2+4)

\>plot2d("fc(x)",-3,3); ...  
\>   x=linspace(0,2,200); xi=flipx(x); ...  
\>   plot2d(x|xi,fc(x)|0\*xi,\>filled,style="/",fillcolor=1,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-090.png](images/Latihan_EMT4Kalkulus%20(1)-090.png)

## 4b. Fungsi yang tidak dapat diintegralkan secara elementer (3

fungsi) Maxima mengembalikan integral tak tentu apa adanya (tidak
terevaluasi).


\>$showev('integrate(x^x,x))


$$\int {x^{x}}{\;dx}=\int {x^{x}}{\;dx}$$\>$showev('integrate(sqrt(1+x^3),x))


$$\int {\sqrt{x^3+1}}{\;dx}=\int {\sqrt{x^3+1}}{\;dx}$$\>$showev('integrate(exp(sin(x)),x))


$$\int {e^{\sin x}}{\;dx}=\int {e^{\sin x}}{\;dx}$$Integral tentu dihitung secara numerik:


\>integrate("x^x",0,1)


    0.783430510712

\>romberg("x^x",0,1)


    0.783430510714

\>integrate("sqrt(1+x^3)",0,2)


    3.2413092632

\>integrate("exp(sin(x))",0,pi)


    6.20875803571

Grafik dan daerah integrasinya:


\>function g1(x) := x^x

\>plot2d("g1(x)",0,2); x=linspace(0,1,200); xi=flipx(x); ...  
\>   plot2d(x|xi,g1(x)|0\*xi,\>filled,style="/",fillcolor=1,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-094.png](images/Latihan_EMT4Kalkulus%20(1)-094.png)

\>function g2(x) := sqrt(1+x^3)

\>plot2d("g2(x)",0,2.5); x=linspace(0,2,200); xi=flipx(x); ...  
\>   plot2d(x|xi,g2(x)|0\*xi,\>filled,style="/",fillcolor=1,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-095.png](images/Latihan_EMT4Kalkulus%20(1)-095.png)

\>function g3(x) := exp(sin(x))

\>plot2d("g3(x)",0,2\*pi); x=linspace(0,pi,200); xi=flipx(x); ...  
\>   plot2d(x|xi,g3(x)|0\*xi,\>filled,style="/",fillcolor=1,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-096.png](images/Latihan_EMT4Kalkulus%20(1)-096.png)

## 4c. Luas daerah antara dua kurva: y=4-x^2 dan y=x+2 Titik potong:

\>sol &= solve(4-x^2=x+2,x); $sol


$$\left[ x=1 , x=-2 \right] $$\>a=solve("(4-x^2)-(x+2)",-3), b=solve("(4-x^2)-(x+2)",2)


    -2
    1

Gambar dan arsir daerahnya:


\>plot2d("4-x^2",-3,2); plot2d("x+2",\>add,color=red); ...  
\>   x=linspace(-2,1,200); xi=flipx(x); ...  
\>   plot2d(x|xi,(4-x^2)|(xi+2),\>filled,style="/",fillcolor=3,\>add):


![images/Latihan_EMT4Kalkulus%20(1)-098.png](images/Latihan_EMT4Kalkulus%20(1)-098.png)

Luas secara eksak dan numerik:


\>$showev('integrate((4-x^2)-(x+2),x,-2,1))


$$\int_{-2}^{1}{-x^2-x+2\;dx}=\frac{9}{2}$$\>integrate("(4-x^2)-(x+2)",-2,1)


    4.5

## 4d. Volume benda putar: V = integral dari a ke b dari pi*f(x)^2 dx

Contoh 1: f(x)=sqrt(x), x dari 0 sampai 4, diputar mengelilingi sumbu
x.


\>$showev('integrate(pi\*(sqrt(x))^2,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$\>integrate("pi\*x",0,4), 8\*pi


    25.1327412287
    25.1327412287

Gambar kurva dan benda putarnya:


\>plot2d("sqrt(x)",0,4):


![images/Latihan_EMT4Kalkulus%20(1)-101.png](images/Latihan_EMT4Kalkulus%20(1)-101.png)

\>x=linspace(0,4,80); t=linspace(0,2pi,60)'; ...  
\>   plot3d(x+0\*t,sqrt(x)\*cos(t),sqrt(x)\*sin(t),\>hue,<frame,zoom=3.5,scale=[1,1,1]):


![images/Latihan_EMT4Kalkulus%20(1)-102.png](images/Latihan_EMT4Kalkulus%20(1)-102.png)

Contoh 2: f(x)=sin(x), x dari 0 sampai pi.


\>$showev('integrate(pi\*sin(x)^2,x,0,pi))


$$\pi\,\int_{0}^{\pi}{\sin ^2x\;dx}=\frac{\pi^2}{2}$$\>integrate("pi\*sin(x)^2",0,pi), pi^2/2


    4.93480220054
    4.93480220054

\>x=linspace(0,pi,80); t=linspace(0,2pi,60)'; ...  
\>   plot3d(x+0\*t,sin(x)\*cos(t),sin(x)\*sin(t),\>hue,<frame,zoom=3.5,scale=[1,1,1]):


![images/Latihan_EMT4Kalkulus%20(1)-104.png](images/Latihan_EMT4Kalkulus%20(1)-104.png)

## 4e. Panjang kurva y=f(x): S = integral dari a ke b dari

sqrt(1+f'(x)^2) dx Contoh 1: f(x)=x^(3/2), x dari 0 sampai 4.


\>plot2d("x^(3/2)",0,4):


![images/Latihan_EMT4Kalkulus%20(1)-105.png](images/Latihan_EMT4Kalkulus%20(1)-105.png)

\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,4))


$$\int_{0}^{4}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{8\,10^{\frac{3}{2}}
 }{27}-\frac{8}{27}$$\>$float(%)


$$\int_{0.0}^{4.0}{\sqrt{2.25\,x+1.0}\;dx}=9.073415289387793$$\>integrate("sqrt(1+9/4\*x)",0,4), 8/27\*(10^(3/2)-1)


    9.07341528939
    9.07341528939

Contoh 2: f(x)=sin(x), x dari 0 sampai pi (tidak elementer, hitung
numerik).


\>plot2d("sin(x)",0,pi):


![images/Latihan_EMT4Kalkulus%20(1)-108.png](images/Latihan_EMT4Kalkulus%20(1)-108.png)

\>integrate("sqrt(1+cos(x)^2)",0,pi)


    3.82019778903

\>romberg("sqrt(1+cos(x)^2)",0,pi)


    3.82019778903

## 4f. Panjang kurva parametrik/kutub: S = integral dari

sqrt(x'(t)^2+y'(t)^2) dt Contoh 1: asteroid x=cos(t)^3, y=sin(t)^3,
0&lt;=t&lt;=2*pi (panjang eksak 6).


\>plot2d("cos(x)^3","sin(x)^3",xmin=0,xmax=2pi,square=1):


![images/Latihan_EMT4Kalkulus%20(1)-109.png](images/Latihan_EMT4Kalkulus%20(1)-109.png)

\>ex &= cos(x)^3; ey &= sin(x)^3;

\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds


$$3\,\cos x\,\sin x\,\sqrt{\sin ^2x+\cos ^2x}$$\>4\*integrate(mxm("ds"),0,pi/2)


    6

\>4\*romberg(mxm("ds"),0,pi/2)


    6

Contoh 2: kardioid r=1+cos(t), x=r*cos(t), y=r*sin(t) (panjang eksak
8).


\>function r(t) &= 1+cos(t); $'r(t)=r(t)


$$r\left(t\right)=\cos t+1$$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=\cos t\,\left(\cos t+1\right)$$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=\left(\cos t+1\right)\,\sin t$$\>plot2d("fx(x)","fy(x)",xmin=0,xmax=2pi,square=1):


![images/Latihan_EMT4Kalkulus%20(1)-114.png](images/Latihan_EMT4Kalkulus%20(1)-114.png)

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\sqrt{2\,\cos t+2}$$\>integrate("ds(x)",0,2\*pi)


    8

\>romberg(&ds(x),0,2\*pi)


    8

## 4g. Kurvatur: kurva elips x^2/4+y^2=1 (a=2, b=1) Representasi: (a)

Kartesius, (b) kutub, (c) parametrik, (d) implisit. Rumus kurvatur
yang dipakai: Kartesius  : k=y''/(1+y'^2)^(3/2) Kutub      :
k=(r^2+2r'^2-r r'')/(r^2+r'^2)^(3/2) Parametrik :
k=(x'y''-y'x'')/(x'^2+y'^2)^(3/2) Implisit   :
k=(Fy^2*Fxx-2*Fx*Fy*Fxy+Fx^2*Fyy)/(Fx^2+Fy^2)^(3/2) (Tanda bergantung
orientasi kurva; bandingkan nilai mutlaknya.)


(a) Kartesius: y=sqrt(1-x^2/4) (bagian atas)


\>function yc(x) &= sqrt(1-x^2/4)


    
                                           2
                                          x
                                 sqrt(1 - --)
                                          4
    

\>function kc(x) &= diff(yc(x),x,2)/(1+diff(yc(x),x)^2)^(3/2)


    
                                                2
                              1                x
                      - -------------- - --------------
                                    2             2
                                   x             x  3/2
                        4 sqrt(1 - --)   16 (1 - --)
                                   4             4
                      ---------------------------------
                                  2
                                 x           3/2
                            (----------- + 1)
                                      2
                                     x
                             16 (1 - --)
                                     4
    

(b) Kutub: r=2/sqrt(cos(t)^2+4*sin(t)^2)


\>function rk(t) &= 2/sqrt(cos(t)^2+4\*sin(t)^2)


    
                                      2
                          -------------------------
                                    2         2
                          sqrt(4 sin (t) + cos (t))
    

\>function kk(t) &= (rk(t)^2+2\*diff(rk(t),t)^2-rk(t)\*diff(rk(t),t,2))/(rk(t)^2+diff(rk(t),t)^2)^(3/2)


    
                                                   2
                      4                       6 sin (t)
            (------------------- - (2 (------------------------
                  2         2                2         2    3/2
             4 sin (t) + cos (t)       (4 sin (t) + cos (t))
                   2                       2       2
              6 cos (t)              54 cos (t) sin (t)
     - ------------------------ + ------------------------))
             2         2    3/2         2         2    5/2
       (4 sin (t) + cos (t))      (4 sin (t) + cos (t))
                                         2       2
               2         2         72 cos (t) sin (t)
    /sqrt(4 sin (t) + cos (t)) + ----------------------)
                                       2         2    3
                                 (4 sin (t) + cos (t))
                                    2       2
               4              36 cos (t) sin (t)   3/2
    /(------------------- + ----------------------)
           2         2            2         2    3
      4 sin (t) + cos (t)   (4 sin (t) + cos (t))
    

(c) Parametrik: x=2cos(t), y=sin(t)


\>function px(t) &= 2\*cos(t)


    
                                   2 cos(t)
    

\>function py(t) &= sin(t)


    
                                    sin(t)
    

\>function kp(t) &= (diff(px(t),t)\*diff(py(t),t,2)-diff(py(t),t)\*diff(px(t),t,2))/(diff(px(t),t)^2+diff(py(t),t)^2)^(3/2)


    
                                 2           2
                            2 sin (t) + 2 cos (t)
                           ------------------------
                                 2         2    3/2
                           (4 sin (t) + cos (t))
    

\>$'kp(t)=trigsimp(kp(t))


$${\it kp}\left(t\right)=-\frac{2}{\sqrt{4-3\,\cos ^2t}\,\left(3\,
 \cos ^2t-4\right)}$$(d) Implisit: F(x,y)=x^2/4+y^2-1


\>function F(x,y) &= x^2/4+y^2-1


    
                                       2
                                  2   x
                                 y  + -- - 1
                                      4
    

\>Fx &= diff(F(x,y),x); Fxx &= diff(F(x,y),x,2); Fy &= diff(F(x,y),y); ...  
\>   Fxy &= diff(diff(F(x,y),x),y); Fyy &= diff(F(x,y),y,2);

\>function ki(x,y) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2)


    
                                          2
                                     2   x
                                  2 y  + --
                                         2
                                --------------
                                         2
                                    2   x  3/2
                                (4 y  + --)
                                        4
    

Bandingkan di satu titik yang sama pada elips: sudut kutub t0=pi/4.


\>t0=pi/4; x0=rk(t0)\*cos(t0); y0=rk(t0)\*sin(t0);

\>s0=arg(x0/2+I\*y0);  // parameter t pada bentuk parametrik

\>abs(kc(x0)), abs(kk(t0)), abs(kp(s0)), abs(ki(x0,y0))


    0.319015379145
    0.319015379145
    0.319015379145
    0.319015379145

Keempat nilai di atas harus sama.


Kurva elips, kurva kurvatur, jari-jari kelengkungan, dan lingkaran
oskulasi:


\>plot2d("px(x)","py(x)",xmin=0,xmax=2pi,square=1,r=2.5):


![images/Latihan_EMT4Kalkulus%20(1)-117.png](images/Latihan_EMT4Kalkulus%20(1)-117.png)

\>plot2d("kp(x)",0,2pi,color=red):


![images/Latihan_EMT4Kalkulus%20(1)-118.png](images/Latihan_EMT4Kalkulus%20(1)-118.png)

\>plot2d("1/kp(x)",0,2pi,color=green):


![images/Latihan_EMT4Kalkulus%20(1)-119.png](images/Latihan_EMT4Kalkulus%20(1)-119.png)

Pusat lingkaran oskulasi (evolut elips):


\>nx &= -diff(py(t),t)/sqrt(diff(px(t),t)^2+diff(py(t),t)^2)


    
                                    cos(t)
                         - -------------------------
                                     2         2
                           sqrt(4 sin (t) + cos (t))
    

\>ny &= diff(px(t),t)/sqrt(diff(px(t),t)^2+diff(py(t),t)^2)


    
                                   2 sin(t)
                         - -------------------------
                                     2         2
                           sqrt(4 sin (t) + cos (t))
    

\>function cx(t) &= px(t)+nx/kp(t)


    
                                           2         2
                              cos(t) (4 sin (t) + cos (t))
                   2 cos(t) - ----------------------------
                                      2           2
                                 2 sin (t) + 2 cos (t)
    

\>function cy(t) &= py(t)+ny/kp(t)


    
                                           2         2
                            2 sin(t) (4 sin (t) + cos (t))
                   sin(t) - ------------------------------
                                     2           2
                                2 sin (t) + 2 cos (t)
    

Gambar: elips (biru), evolut (hijau), satu lingkaran oskulasi di
s=pi/4 (merah), beserta jari-jarinya.


\>s=pi/4; R=1/kp(s); ...  
\>   plot2d("px(x)","py(x)",xmin=0,xmax=2pi,square=1,r=2.5,color=blue); ...  
\>   plot2d("cx(x)","cy(x)",xmin=0,xmax=2pi,\>add,color=green); ...  
\>   plot2d(cx(s)+R\*cos(x),cy(s)+R\*sin(x),xmin=0,xmax=2pi,\>add,color=red); ...  
\>   plot2d([px(s),cx(s)],[py(s),cy(s)],\>add,color=red); ...  
\>   plot2d(px(s),py(s),\>points,\>add,color=red):


![images/Latihan_EMT4Kalkulus%20(1)-120.png](images/Latihan_EMT4Kalkulus%20(1)-120.png)

Contoh kurva kedua (opsional): katenari y=cosh(x), kurvatur
k=1/cosh(x)^2.


\>function yk(x) &= cosh(x)


    
                                   cosh(x)
    

\>function kk2(x) &= diff(yk(x),x,2)/(1+diff(yk(x),x)^2)^(3/2); $'kk2(x)=trigsimp(kk2(x))


$${\it kk_2}\left(x\right)=\frac{1}{\cosh ^2x}$$\>plot2d(["yk(x)","kk2(x)"],-3,3,color=[blue,red]):


![images/Latihan_EMT4Kalkulus%20(1)-122.png](images/Latihan_EMT4Kalkulus%20(1)-122.png)

