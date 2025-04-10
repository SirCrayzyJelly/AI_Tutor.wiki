# PERT graf

**PERT graf** (Program Evaluation Review Technique) pomaže u vizualizaciji vremenskog okvira projekta, ovisnosti između zadataka i kritičkog puta, čime se omogućuje učinkovitije upravljanje resursima i pravovremeno prepoznavanje mogućih kašnjenja.

### <u>PERT graf</u>
<br></br>
![Ovdje se nalazi slika izrađenog PERT grafa s označenim kritičnim putem](https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/pert.png)
_Za stvaranje grafa koristila se web aplikacija [Draw.io](https://app.diagrams.net/)._
<br></br>

* Čvorovi: Predstavljaju ključne točke u projektu, poput početka ili završetka zadatka.
* Strelice: Pokazuju ovisnosti između zadataka i redoslijed u kojem moraju biti izvedeni.
* Kritični put (označen zvijezdicom): Najdulji niz ovisnih zadataka koji određuju minimalno/maksimalno vrijeme potrebno za završetak projekta.

<br></br>

### <u>Tablica zadataka s trajanjem i preduvijetima</u>

| ID  | ZADATAK                    | TRAJANJE | PREDUVJETI         |
|:---:|----------------------------|:---------:|:------------------:|
| A   | Ciljevi projekta           | 1        | -                  |
| B   | Odabir tehnologija         | 1        | A                  |
| C   | Uloge u timu               | 1        | A                  |
| D   | Spoj strimlita i Gemini    | 4        | A, B               |
| E   | Vektorizacija              | 3        | D, F               |
| F   | Baza podataka              | 3        | B                  |
| G   | Logika kviza               | 5        | E, F               |
| H   | Povijest                   | 4        | E, F               |
| I   | Error handling             | 3        | G, H               |
| J   | Spremanje upita            | 5        | G, H               |
| K   | API                        | 5        | D                  |
| L   | Autentifikacija            | 3        | F                  |
| M   | Dizajn                     | 4        | A, C               |
| N   | Traka za pitanja           | 1        | M                  |
| O   | Mjesto za odgovor AI       | 1        | M                  |
| P   | Gumb za povijest           | 1        | H, M               |
| Q   | Gumb za kviz               | 1        | G, M               |
| R   | Padajući izbornik kolegija | 3        | M                  |
| S   | UI – Prijava               | 2        | L, M               |
| T   | PDF Kolegija               | 5        | M                  |
| U   | Link web stranice          | 2        | T                  |
| V   | Pitanja za kviz            | 2        | T                  |
| X   | Testiranje                 | 4        | N, O, P, Q, R, S, U, V |

Tablica prikazuje zadatak, predviđeno trajanje i preduvijet za svaki čvor.
Na temelju ovih informacija i poznavanja apsolutnog početka i apsolutnog završetka svakog čvora može se odrediti tablica predviđenog trajanja svakoga zadatka te se može odrediti i kritični put.

<br></br>
### <u>Tablica vremena i kritičnog puta</u>

| ID  | POČETNO APOSLOUTNO VRIJEME | NAJKASNIJE POČETNO VRIJEME  | ZAVRŠNO APSOLUTNO VRIJEME  | NAJKASNIJE ZAVRŠNO VRIJEME  | KRITIČNI PUT  |
|:---:|:--------------------------:|:---------------------------:|:--------------------------:|:---------------------------:|:-------------:|
| A   |             0             |             0              |             1             |             1              |       *       |
| B   |             1             |             1              |             2             |             2              |       *       |
| C   |             1             |             3              |             2             |             4              |               |
| D   |             2             |             2              |             6             |             6              |       *       |
| E   |             6             |             6              |             9             |             9              |       *       |
| F   |             2             |             3              |             5             |             6              |               |
| G   |             9             |             9              |            14             |            14              |       *       |
| H   |             9             |            10              |            13             |            14              |               |
| I   |            14             |            16              |            17             |            19              |               |
| J   |            14             |            14              |            19             |            19              |       *       |
| K   |             6             |            14              |            11             |            19              |               |
| L   |             5             |            10              |             8             |            13              |               |
| M   |             2             |             4              |             6             |             8              |               |
| N   |             6             |            14              |             7             |            15              |               |
| O   |             6             |            14              |             7             |            15              |               |
| P   |            13             |            14              |            14             |            15              |               |
| Q   |            14             |            14              |            15             |            15              |       *       |
| R   |             6             |            12              |             9             |            15              |               |
| S   |             8             |            13              |            10             |            15              |               |
| T   |             6             |             8              |            11             |            13              |               |
| U   |            11             |            13              |            13             |            15              |               |
| V   |            11             |            13              |            13             |            15              |               |
| X   |            15             |            15              |            19             |            19              |       *       |

<br></br>
Prema tablici može se zaključiti da je _kritički put_: A, B, D, E, G, J, Q, X.


