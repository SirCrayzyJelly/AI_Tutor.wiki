# Metrike

Metrike, odnosno mjerenje koda pomoću raznih knjižnica vrlo je moćan alat pri razvoju bilo kojeg softvera. Na ovom projektu nisu bile korištene u svakom aspektu programa niti su sve sugestije bile realizirane, ali su pomogle prilikom riješavanja velikih problema, pretežito pri nemogućnosti pokretanja koda.

<br>

```bash
pip install pylint
```
_Za mjerenje koristili smo Pylint_

<br><br>
**Nadalje prikazat će se primjer uspiješno provedenog mjerenja na vrlo jednostavnom kodu i vrlo jednostavnim promjenama:**

1. Provođenje testiranja određenog kod. Kao rezultat dobivamo greške i potrebne promjen te ocijenu koda (u našem primjeru nedostaje dokumentacija koda te definiranje tipa podataka u self.return).

<p align="center">
  <table width="100%">
    <tr>
      <td align="center" width="33%">
        <img src="https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/Kod%20prije%20mjerenjna.png?raw=true" width="90%"/><br/>
        <small>Kod prije mjerenja</small>
      </td>
      <td align="center" width="33%">
        <img src="https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/Rezultat%20mjerenja.png?raw=true" width="90%"/><br/>
        <small>Rezultat mjerenja</small>
      </td>
      <td align="center" width="33%">
        <img src="https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/Ocjena%20prije%20promjene.png?raw=true" width="90%"/><br/>
        <small>Ocjena prije promjene</small>
      </td>
    </tr>
  </table>
</p>

<br><br>

2. Ispravljanje originalnog koda te ponovno testiranje promijenjenog koda

<p align="center">
  <table width="100%">
    <tr>
      <td align="center" width="50%">
        <img src="https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/Kod%20poslije%20ispravljanja.png" width="90%"/><br/>
        <small>Kod poslije implementacije promjena</small>
      </td>
      <td align="center" width="50%">
        <img src="https://github.com/SirCrayzyJelly/AI_Tutor/blob/main/Wiki%20slike/Ocjena%20poslije%20promjene.png" width="90%"/><br/>
        <small>Rezultat mjerenja poslije promjene</small>
      </td>
    </tr>
  </table>
</p>
