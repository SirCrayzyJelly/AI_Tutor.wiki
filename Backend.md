## Django baza podataka

<br></br>

Uporabom **django** knjižnice napravljen je _"Web framework"_ koji pomaže pri brzom razvoju web aplikacije, a za spremanje i manipulaciju podatcima koristi **SQLite** ili **MySQL**.
<br></br>

### Upute za postavljanje baze podataka u vlastitom radnom okruženju:
1. Preuzmi posljednju verziju s main brancha
2. Prati bash komande:

###
```bash
pip install django

# Za naredne komende potrebno je smjestiti se u folder u kojem je manage.py
python manage.py makemigrations 
python manage.py migrate
python load_from_file.py # Uvoz aktualnih podataka iz initial_data.json
python manage.py runserver   # Ako želimo pristupiti django serveru da provjerimo bazu podataka; Username je ime developera i vama dojijeljena lozinka
```
>Visit: http://127.0.0.1:8000/admin/ to view and manage your data.

<br></br>
Osim osnovnih postavka kao što je kreacija i uključivanje aplikacije za razvoj bilo je potrebno kreirati <u>modul</u> formata CSV dokumenta (lekcija, pitanje, odgovor, link) te python skriptu (_** import_qa_csv.py**_) za čitanje CSV datoteke, raščlanbu i spremanje podataka u kreirani modul (klasu) _**QAEntry**_.
> Paziti da skripta ima pravilno kodiranje (utf-8 u ovom slučaju) te da CSV datoteka bude u istom kodiranju. 
<u>Predlaze se radi jednostavnosti da se CSV fromat sprema u Notepad (.txt) datoteku radi lakšeg određivanja kodiranja</u>

<br></br>
Kako bi se provela provjera i radi lakšeg upravnjanja pod **admin.py** dodaje se:
```python
from django.contrib import admin
from .models import Message

admin.site.register(Message)
```

_Kreiranje (učitavanje) našeg iskodiranog modula QAEntry_
```bash
python manage.py makemigrations
python manage.py migrate
```

_Kreiranje servera:_
```bash
python manage.py createsuperuser
```

<br></br>
<br></br>

### Učitavanje i spremanje baze u svoje razvojno okruženje
Baza je spremljena u initial_data.json dokumentu kako bi se baza mogal normalno prenositi te koristiti.
```bash
# Backup (izvoz podataka iz baze)
python dump_to_file.py

# Restore (uvoz podataka u bazu)
python load_from_file.py
```

<br></br>
Kada se naprave promijene na **bazi podataka** ili u **model.py** potrebno je provesti sljedeće korake:
```bash
python manage.py makemigrations
python manage.py migrate
python dump_to_file.py
```


<br></br>
<br></br>

### Pokretanje i upravljanje programom
Ako je sve isprogramirano kako treba, CSV je ispravnog fromata i ispravnog kodiranja može se započeti s uporabom skripte za učitavanje podataka iz CSV formata u bazu.
```bash
python manage.py migrate   # Obavezno - kreira db.sqlite3 koji je specifičan za svakog korisnika; db.sqlite3 obavezno dodati u .env datoteku

python manage.py import_qa_csv <path/to/your/CSV/file> --subject "Programsko inženjerstvo"  
# Ako je skripta uspješno izvršena trebali bi dobiti poruku: "CSV file has been imported successfully!"
# Umjesto "Programsko inženjerstvo" piše se kolegij na koji se odnose navedena pitanja
```