Welcome to the pisi-farm wiki!

Pisi isletim sistemi icin dagitik paket derleme sistemi. Seti@home benzeri bir yapi tasarliyoruz. 
Merkezde, github'a yapilan commitleri alan bir uygulama, derlenmesi gereken paketleri saptayip,
is kuyruguna ekleyecek. 

Gönullu kullanicilarin sistemlerinde calisacak uygulama, bu is kuyrugundan paket adi alip, kendi yerel
sistemlerinde calisacak olan bir docker imaji icinde paketin derlenmesi ve pisi dosyasinin olusturulmasi 
islemini gerceklestirecek. Uretilen dosya, merkeze, ya da paketlerin bulundugu baska bir sunucuya gonderilecek.

Parcalar:

* [Merkez Kuyruk Yoneticisi](merkez)
  * [Merkez Kurulumu] (merkez-kurulum)
    * [Flask, SQLAlchemy] (merkez-flask)
    * [Veritabani, Postgresql] (merkez-postgresql)
    * [Apache, php] (merkez-apache-php)
* [Gönullulerde calisacak uygulama](gonullu)

