# Priprema okruženja i pokretanje projekta
## Zahtjevi
1. Instaliran _Python 3.11_
2. Instaliran _Visual Studio code_
3. Instaliran _Google_

# 
Cilj ovog postupka je postaviti razvojno okruženje za rad na _Python_ web aplikaciji koja koristi _FastAPI_ za backend i _Streamlit_ za frontend prikaz rezultata. Uz to koristimo _Google AI_ alate i generiramo PDF kopiju razgovora pomoću FPDF biblioteke.
# 

## Instalacija _Anakonde_ i izrada okruženja
Instalacijom _Anakonde_ i kreiranjem virtualnog okruženja (AI_Tutor) osiguravamo da svi potrebni paketi budu izolirani i da različiti projekti ne smetaju jedan drugome.

Prateći video: [Instalacija _Anaconde_](https://www.youtube.com/watch?v=mg6cMkz9Q0c)
#
Nakon instalacije pokrećemo _Anaconda_ _Prompt_, dobiti ćemo prazan prozor gdje prvo stvaramo okruženje sa naredbom:
```bash
conda create --name AI_Tutor python=3.11
```
Zatim ulazimo u okruženje:
```bash
conda activate AI_Tutor
```
#
U okruženju treba instalirati pakete potrebne za pokrenuti projekt:

**1. Ažurirati pip:**
```bash
python -m pip install --upgrade pip
```
Ažurira se pip na najnoviju verziju kako bi se osigurala kompatibilnost prilikom instalacije ostalih paketa.

**2. Instalirati streamlit:**
```bash
pip install streamlit
```
Streamlit se koristi za razvoj jednostavnog i interaktivnog korisničkog sučelja u web pregledniku.

**3. Instalirati Fastapi:**
```bash
pip install fastapi uvicorn
```
FastAPI i Uvicorn omogućuju razvoj i pokretanje brzog backend API-ja temeljenog na Pythonu.

**4. Instalirati FPDF:**
```bash
pip install fpdf2
```
FPDF2 služi za generiranje PDF dokumenata unutar aplikacije.

**5. Instalirati google alat:**
```bash
pip install google-genai
```
Instaliraju se biblioteke za rad s Google Cloud uslugama i GenAI funkcionalnostima.

Nakon instalacije prozor možete zatvoriti i prebaciti se na VS code

## Postavljanje anaconda okruženja

Da bi projekt radio treba ga postaviti na okruženje stvoreno u prijašnjem koraku. Pritiskom na ctrl+ shift + p izaberemo python:Select Interpreter , zatim odaberemo prijašnje stvoreno okruženje: _python3.11.11('AI_Tutor')_.

## Pokretanje programa
Sljedeće dvije komande pokrenuti u dva različita terminala, najlakši način je koristiti split-ane terminale.

Da bi došli do split-anog terminala kliknemo na _Terminal_ -> _New Terminal_ zatim _Terminal _-> _Split Terminal_ ili kraticom na tipkovnici Ctrl+Shift+5 ili najjednostavniji način pritiskom na označenu tipku:

![](https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/terminal.png)

Zatim u oba terminala upisujemo naredbu za promjenu direktorija u Stremlit direktorij

```bash
cd Streamlit
```

U jednom od terminala prvo pokrenuti komandu(ako se ona ne pokrene prva, neće raditi): 
```bash
python -m uvicorn main:app --reload
```
Služi za pokretanje web aplikacije koja je napisana koristeći _FastAPI  framework_, pri čemu se koristi _Uvicorn_ kao ASGI server.

Na drugom terminalu pokrenuti komandu(nakon što se prva komanda uspješno izvršila): 
```bash
streamlit run streamlit_app.py
```
Pokreće aplikaciju koja je razvijena pomoću _Streamlit_ biblioteke i zajedno s time pokreće _Google_ preglednik s web karticom. 
