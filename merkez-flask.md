# Flask, SqlAlchemy 

Merkezdeki butun islemleri yonetecek olan uygulamayi, [flask](http://flask.pocoo.org/) ile yazacagiz. 
Flask kurulumunu virtualenv icinde yapacagiz. Bu yuzden, oncelikle python-setuptools paketine ihtiyacimiz var:

    $ sudo pisi it python-setuptools

python-setuptools paketinin ardindan, easy_install uygulamasini kullanarak virtualenv kurulumunu yapariz:

    $ sudo easy_install virtualenv

Uygulamamizin bulunacagi dizini hazirlamak icin:

    $ virtualenv merkez 

Bu komut ile, bulundugunuz dizinde merkez adinda bir dizin olusturulur ve bu dizin icinde kullanilmak uzere python dosyalar, kutuphaneleri kopyalanir. Bu dizini aktive edip, icine  flask kurulumu yapmak icin:

    $ cd merkez
    $ . bin/activate

komutlari kullanilir. Bu asamadan sonra yapacagimiz butun python modul yuklemeleri, merkez dizini altinda olacaktir. Simdi sirada, flask kurulumu var:

    (flask) flask $ pip install flask
    Collecting flask
       Using cached Flask-0.10.1.tar.gz
    Collecting Werkzeug>=0.7 (from flask)
       Using cached Werkzeug-0.10.4-py2.py3-none-any.whl
    Collecting Jinja2>=2.4 (from flask)
       Using cached Jinja2-2.7.3.tar.gz
    Collecting itsdangerous>=0.21 (from flask)
       Using cached itsdangerous-0.24.tar.gz
    Collecting markupsafe (from Jinja2>=2.4->flask)
      Using cached MarkupSafe-0.23.tar.gz
    Installing collected packages: Werkzeug, markupsafe, Jinja2, itsdangerous, flask
      Running setup.py install for markupsafe
      Running setup.py install for Jinja2
      Running setup.py install for itsdangerous
      Running setup.py install for flask
    Successfully installed Jinja2-2.7.3 Werkzeug-0.10.4 flask-0.10.1 itsdangerous-0.24 markupsafe-0.23

Veritabani kullanimi icin SQLAlchemy kurulu:
  
    (flask) flask $ pip install Flask-SQLAlchemy

Postgresql destegi icin:

    (flask) flask $ pip install  psycopg2

