# Student Directory — proiect inițial

Exercițiu de aprofundare pentru cursurile 7 și 8 de Tehnologii Web, anul universitar 2026–2027.

Proiectul oferă structura inițială a aplicației Student Directory și permite obținerea listei studenților din exemplul prezentat la curs. Completați cele șase secțiuni marcate `TODO` în cod și răspunsurile din acest fișier, conform enunțului exercițiului și materialelor de curs.

## Instalare și pornire

Utilizați Python 3.10 sau o versiune ulterioară compatibilă cu Django 5.2. Verificați versiunea instalată prin comanda `python3 --version` pe macOS/Linux sau `py --version` pe Windows.

Dezarhivați fișierul `student-directory-starter.zip` și deschideți un terminal în directorul care conține folderul extras. Executați comenzile corespunzătoare sistemului de operare. Dacă terminalul este deja deschis în folderul `student-directory-starter`, omiteți comanda `cd student-directory-starter`.

macOS / Linux:

```sh
cd student-directory-starter
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Windows PowerShell:

```powershell
cd student-directory-starter
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Dacă activarea mediului virtual este blocată în PowerShell, omiteți comanda de activare și utilizați `.\.venv\Scripts\python.exe` în loc de `python` în comenzile ulterioare.

După pornirea serverului, deschideți <http://127.0.0.1:8000/api/students/>. Răspunsul trebuie să conțină lista celor doi studenți, în format JSON. Opriți serverul cu Ctrl+C.

Ruta `/` nu este definită în proiect; accesarea adresei <http://127.0.0.1:8000/> returnează codul HTTP 404.

Datele despre studenți sunt fictive și sunt păstrate în lista Python `STUDENTS`. Comanda `migrate` creează tabelele standard Django în baza SQLite. Datele din `STUDENTS` nu sunt salvate în această bază.

Configurația proiectului și valoarea demonstrativă a parametrului `SECRET_KEY` sunt destinate exclusiv rulării locale.

## Structura proiectului

```text
student-directory-starter/
├── manage.py
├── requirements.txt
├── README.md
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── students/
    ├── __init__.py
    ├── apps.py
    ├── admin.py
    ├── models.py
    ├── migrations/__init__.py
    ├── urls.py
    ├── views.py
    └── tests.py
```

## E1 — Analiza structurii proiectului

| Fișier | Rol |
| --- | --- |
| `config/settings.py` | Aici sunt setările generale ale proiectului: ce aplicații sunt active (inclusiv aplicația `students`), baza de date folosită, gazdele permise și regulile de securitate. |
| `config/urls.py` | Este punctul principal de intrare pentru adresele URL. El preia cererile care încep cu `api/` și le trimite mai departe către fișierul de rute al aplicației `students`.|
| `students/urls.py` | Face legătura între adresele URL specifice aplicației (cum ar fi `/students/`, `/students/2/` sau `/health/`) și funcțiile din `views.py` care trebuie să le rezolve. |
| `students/views.py` | Conține funcțiile propriu-zise care procesează cererile, verifică ce metodă HTTP s-a folosit, caută datele în lista `STUDENTS` și trimit răspunsul înapoi în format JSON (sau eroare 404). |
| `students/tests.py` | Este fișierul unde scriem teste automate ca să verificăm rapid dacă endpoint-urile returnează codurile HTTP și datele JSON așteptate. |

Când un client face o cerere, de exemplu `GET /api/students/2/`, aceasta trece mai întâi prin straturile de middleware din `settings.py`, care o pregătesc și verifică diverse reguli de securitate. 

Apoi, Django se uită în `config/urls.py`, vede că adresa începe cu `api/` și o pasează către `students/urls.py`. Acolo se găsește potrivirea cu ruta `students/<int:student_id>/`, iar Django extrage cifra `2` ca număr întreg și apelează funcția `student_detail` din `students/views.py`. 

Înainte să ruleze funcția, se verifică dacă metoda HTTP este permisă (prin decoratorul `@require_GET`). Funcția caută studentul cu ID-ul `2` în lista `STUDENTS` și returnează un `JsonResponse` cu codul 200 (sau ridică `Http404` dacă nu îl găsește). La final, răspunsul trece din nou prin middleware și ajunge înapoi la client.

## E3 — Testarea serviciului REST

### Verificarea răspunsurilor HTTP

Verificați cele cinci cereri din tabel. Coloana a doua descrie comportamentul proiectului inițial, iar coloana a treia indică rezultatele cerute după completarea exercițiului.

| Cerere | În proiectul inițial | După completarea exercițiului |
| --- | --- | --- |
| GET `/api/students/` | 200, lista celor doi studenți | 200, lista studenților |
| GET `/api/students/2/` | 404, rută nedefinită | 200, datele studentului Radu Ionescu |
| GET `/api/students/999/` | 404, rută nedefinită | 404, student inexistent |
| GET `/api/health/` | 404, rută nedefinită | 200, `{"status": "ok"}` |
| POST `/api/students/` prin Django Test Client | 200, metoda nu este încă restricționată | 405, metodă nepermisă |

Mențineți serverul pornit în primul terminal. Dacă l-ați oprit, porniți-l din nou prin comanda `python manage.py runserver`, din folderul proiectului, cu mediul virtual activat. Deschideți un al doilea terminal și executați următoarele comenzi pentru cererile GET:

```sh
curl -i http://127.0.0.1:8000/api/students/
curl -i http://127.0.0.1:8000/api/students/2/
curl -i http://127.0.0.1:8000/api/students/999/
curl -i http://127.0.0.1:8000/api/health/
```

Pe Windows, utilizați `curl.exe` în loc de `curl`.

Pentru verificarea cererii POST, accesați folderul `student-directory-starter` în al doilea terminal și activați mediul virtual:

macOS / Linux:

```sh
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Apoi deschideți consola Django:

```sh
python manage.py shell
```

Executați în consolă:

```python
from django.test import Client, override_settings

with override_settings(ALLOWED_HOSTS=["testserver"]):
    response = Client().post("/api/students/")
    print(response.status_code)
```

În consola interactivă standard, apăsați Enter pe o linie goală pentru a executa blocul. După aplicarea decoratorului `require_GET`, rezultatul trebuie să fie 405. Închideți consola prin comanda `exit()`.

Django Test Client nu verifică implicit protecția CSRF. O cerere POST trimisă prin curl poate primi codul 403 din cauza acestei protecții, înainte de executarea funcției care tratează cererea.

### Testul automat

În `students/tests.py`, completați secțiunea `TODO 6` prin adăugarea unui test pentru `/api/health/`. Testul trebuie să verifice atât codul HTTP 200, cât și conținutul JSON `{"status": "ok"}`.

Din folderul proiectului, cu mediul virtual activat, executați:

```sh
python manage.py test students
```

Proiectul inițial conține un singur test, pentru lista studenților. Acest test este deja implementat; executarea sa cu succes nu confirmă îndeplinirea celorlalte cerințe.

### Rezultatele verificărilor

Versiunile Python și Django utilizate: `Python 3.12.10` și `Django 5.2.20`

Rezultatul executării testelor automate: 
Found 2 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
..
----------------------------------------------------------------------
Ran 2 tests in 0.003s

OK
Destroying test database for alias 'default'...

Dovezi pentru cele cinci cereri din tabel: 
GET /api/students/ -> HTTP/1.1 200 OK, răspuns: {"items": [{"id": 1, "name": "Ana Popescu", "year": 3}, {"id": 2, "name": "Radu Ionescu", "year": 3}]}
GET /api/students/2/ -> HTTP/1.1 200 OK, răspuns: {"id": 2, "name": "Radu Ionescu", "year": 3}
GET /api/students/999/ -> HTTP/1.1 404 Not Found (Page not found at /api/students/999/ - Student not found)
GET /api/health/ -> HTTP/1.1 200 OK, răspuns: {"status": "ok"}
POST /api/students/ prin Django Test Client -> 405 (Method Not Allowed (POST): /api/students/)

## E4 — Explicarea soluției

1. De ce este utilizată metoda HTTP GET pentru obținerea informațiilor despre studenți?

   Folosim `GET` pentru că vrem doar să citim datele despre studenți, fără să modificăm nimic pe server. Este o metodă sigură (nu schimbă starea aplicației) și idempotentă, adică oricât de des am trimite aceeași cerere, primim același rezultat fără efecte secundare.

2. Care este diferența dintre `HttpResponse` și `JsonResponse` în Django?

   HttpResponse este un răspuns simplu, general (folosit de obicei pentru text sau HTML) în care trebuie să formatăm manual conținutul. JsonResponse este gândit special pentru API-uri: primește direct un dicționar sau o listă din Python, le transformă automat în format JSON și setează antetul `Content-Type` la `application/json`.

3. Cum identifică Django funcția care trebuie executată pentru un anumit URL?

   Django ia adresa URL cerută și o compară pe rând cu rutele definite în `config/urls.py`. Când ajunge la `include("students.urls")`, continuă căutarea în `students/urls.py` până găsește primul șablon care se potrivește, extrage eventualii parametri (cum este `student_id`) și apelează funcția view asociată acelei rute.

4. De ce este potrivit codul HTTP 404 atunci când studentul solicitat nu există?

   Codul `404 Not Found` îi transmite clar clientului că cererea a fost înțeleasă, dar resursa căutată (studentul cu ID-ul respectiv) nu există pe server. Este mult mai corect să folosim 404 decât să returnăm codul 200 cu un mesaj de eroare ascuns în JSON.

## Declararea utilizării instrumentelor de inteligență artificială

Am folosit Gemini ca suport pe parcursul temei: m-a ajutat să înțeleg mai ușor ce am de completat în fiecare fișier, mi-a explicat cum se folosește decoratorul `@require_GET` și cum se scrie un test în Django, și m-a ajutat să îmi formulez mai clar răspunsurile din acest fișier. După ce am completat codul, am verificat singur că totul merge bine rulând testele automate (`python manage.py test students`) și testând fiecare adresă în terminal cu `curl` și în consola Django.

## Predare

Includeți în arhiva cu rezolvarea individuală codul sursă, fișierul `README.md` cu răspunsurile și rezultatele verificărilor, testele și `requirements.txt`.

Înainte de arhivare, excludeți directoarele `.venv` și `__pycache__`, baza locală `db.sqlite3` și fișierele temporare. Nu includeți parole, token-uri sau chei API.
