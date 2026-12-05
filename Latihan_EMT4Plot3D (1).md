# Latihan Plot 3D dengan EMT
Jalankan tiap baris perintah (diawali tanda &gt;) dengan menekan Enter di EMT.


# Latihan 1: Fungsi Dua Variabel

Soal: Gambar permukaan z=x^2-y^2 (pelana) dan z=sin(x)*cos(y).


\>plot3d("x^2-y^2",r=2,\>hue,angle=40Â°,zoom=3):


    Variable Â not found!
    Error in degree
    Error in:
    plot3d("x^2-y^2",r=2,&gt;hue,angle=40Â°,zoom=3): ...
                                        ^

\>plot3d("sin(x)\*cos(y)",r=pi,\>hue,n=60):


![images/Latihan_EMT4Plot3D%20(1)-001.png](images/Latihan_EMT4Plot3D%20(1)-001.png)

Soal: Gambar z=x*exp(-x^2-y^2) dengan sudut pandang dan warna berbeda.


\>plot3d("x\*exp(-x^2-y^2)",r=2,\>hue,<frame,angle=-30Â°,height=40Â°):


    Variable Â not found!
    Error in degree
    Error in:
    ... t3d("x*exp(-x^2-y^2)",r=2,&gt;hue,&lt;frame,angle=-30Â°,height=40Â°) ...
                                                         ^

# Latihan 2: Plot Kontur

Soal: Gambar garis kontur dari z=x^2+y^2 pada level 0.5 sampai 4.


\>plot2d("x^2+y^2",r=2,level=0.5:0.5:4,color=blue,n=100):


![images/Latihan_EMT4Plot3D%20(1)-002.png](images/Latihan_EMT4Plot3D%20(1)-002.png)

Soal: Gambar kontur terisi untuk z=x^2-y^2 antara level -1 dan 1.


\>plot2d("x^2-y^2",r=2,level=[-1;1],style="#",color=green,n=100):


![images/Latihan_EMT4Plot3D%20(1)-003.png](images/Latihan_EMT4Plot3D%20(1)-003.png)

# Latihan 3: Plot Implisit

Soal: Gambar lingkaran x^2+y^2=1 dan kurva x^3+y^3=3xy (folium Descartes).


\>plot2d("x^2+y^2-1",r=1.5,level=0,n=100):


![images/Latihan_EMT4Plot3D%20(1)-004.png](images/Latihan_EMT4Plot3D%20(1)-004.png)

\>plot2d("x^3+y^3-3\*x\*y",r=3,level=0,n=100):


![images/Latihan_EMT4Plot3D%20(1)-005.png](images/Latihan_EMT4Plot3D%20(1)-005.png)

Soal: Gambar bola x^2+y^2+z^2=1 sebagai plot implisit 3D.


\>function f(x,y,z) ...


    return x^2+y^2+z^2-1;
    endfunction
</pre>
\>plot3d("f(x,y,z)",xmin=-1.2,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.2, ...  
\>     implicit=1,n=40,angle=-30Â°,zoom=2.5):


    Variable Â not found!
    Error in degree
    Error in:
    ... zmin=-1.2,zmax=1.2,   implicit=1,n=40,angle=-30Â°,zoom=2.5): ...
                                                         ^

# Latihan 4: Plot Data 3D (Koordinat)

Soal: Gambar torus dengan jari-jari besar 2 dan jari-jari kecil 1 dari tiga matriks X,Y,Z.


\>t=linspace(0,2pi,100); s=linspace(0,2pi,50)'; ...  
\>   x=(2+cos(s))\*cos(t); y=(2+cos(s))\*sin(t); z=sin(s)+0\*t; ...  
\>   plot3d(x,y,z,\>hue,<frame,zoom=3.5,scale=[1,1,1]):


![images/Latihan_EMT4Plot3D%20(1)-006.png](images/Latihan_EMT4Plot3D%20(1)-006.png)

Soal: Gambar helikoid x=r*cos(a), y=r*sin(a), z=a.


\>r=linspace(0,1,30); a=linspace(0,4pi,100)'; ...  
\>   plot3d(r\*cos(a),r\*sin(a),a+0\*r,\>hue,zoom=3):


![images/Latihan_EMT4Plot3D%20(1)-007.png](images/Latihan_EMT4Plot3D%20(1)-007.png)

# Latihan 5: Plot Statistik

Soal: Lempar dadu 100 kali sebanyak 5 percobaan, lalu tampilkan frekuensi tiap sisi dengan columnsplot3d.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/Latihan_EMT4Plot3D%20(1)-008.png](images/Latihan_EMT4Plot3D%20(1)-008.png)

# Latihan 6: Permukaan Benda Putar

Soal: Putar kurva r(u)=0.6+0.3*sin(2u), 0&lt;=u&lt;=3, mengelilingi sumbu z (bentuk vas).


\>u=linspace(0,3,60); r=0.6+0.3\*sin(2\*u); s=linspace(0,2pi,100)'; ...  
\>   plot3d(r\*cos(s),r\*sin(s),u+0\*s,\>hue,<frame,zoom=3.5,scale=[1,1,1]):


![images/Latihan_EMT4Plot3D%20(1)-009.png](images/Latihan_EMT4Plot3D%20(1)-009.png)

Soal: Putar kurva z=x^2, 0&lt;=x&lt;=1, mengelilingi sumbu z (paraboloid).


\>x=linspace(0,1,50); s=linspace(0,2pi,100)'; ...  
\>   plot3d(x\*cos(s),x\*sin(s),x^2+0\*s,\>hue,zoom=3):


![images/Latihan_EMT4Plot3D%20(1)-010.png](images/Latihan_EMT4Plot3D%20(1)-010.png)

# Latihan 7: Plot 3D Khusus dan Animasi

Soal: Putar sudut pandang plot z=x^2+y^3 menggunakan rotate.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/Latihan_EMT4Plot3D%20(1)-011.png](images/Latihan_EMT4Plot3D%20(1)-011.png)

# Latihan 8: Povray

Syarat: Povray sudah terpasang dan variabel defaultpovray sudah diatur.


\>load povray;


Soal: Gambar permukaan x^2+y^2 transparan dengan garis level.


\>pov3d("x^2+y^2",look=povlook(cyan,0.2),level=0.5:0.5:2,zoom=3.5);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Soal: Gambar sebuah bola merah dan kubus hijau dalam satu adegan, lengkap dengan sumbu.


\>povstart(angle=120Â°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(povsphere([0.5,0.5,0.5],0.4,povlook(red))); ...  
\>   writeln(povbox([1,0,0],[1.6,0.6,0.6],povlook(green))); ...  
\>   writeAxes(0,2,0,1.5,0,1.5); ...  
\>   povend();


    Variable Â not found!
    Error in degree
    Error in:
    povstart(angle=120Â°,center=[0.5,0.5,0.5],zoom=3.5); writeln(p ...
                        ^

# Latihan 9: Soal Tantangan

Soal: Gambar himpunan titik di bidang kompleks yang hasil kali jaraknya ke 1 dan -1 sama dengan 1 (lemniskat Bernoulli) sebagai kurva level.


\>plot2d("((x-1)^2+y^2)\*((x+1)^2+y^2)-1",r=2,level=0,n=100):


![images/Latihan_EMT4Plot3D%20(1)-012.png](images/Latihan_EMT4Plot3D%20(1)-012.png)

Soal: Gambar kurva level yang sama sebagai permukaan 3D dengan pov3d.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2,angle=-120Â°, ...  
\>     level=1/40,dlevel=0.005,light=[-1,1,1],height=10Â°,n=50,<fscale,zoom=3.8);


    Variable Â not found!
    Error in degree
    Error in:
    ... "((x-1)^2+y^2)*((x+1)^2+y^2)/40",r=2,angle=-120Â°,   level=1/4 ...
                                                         ^

