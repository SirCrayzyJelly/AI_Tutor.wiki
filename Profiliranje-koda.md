# Profiliranje koda

Profileri su alati koji omogućuju detaljnu analizu ponašanja softvera tijekom njegovog izvođenja. Oni pomažu u prepoznavanju problematičnih dijelova koda koji mogu uzrokovati smanjenje učinkovitosti programa. U našem projektu koristili smo nekoliko alata za profiliranje, a među njima se posebno ističe cProfile — Pythonov ugrađeni modul koji precizno mjeri vrijeme izvršavanja pojedinih dijelova koda. Ipak, najveći dio testiranja odvijao se klasičnom metodom „pokreni i isprobaj“, kroz praktične provjere rada aplikacije.

Na slici je prikazan primjer pokretanja cProfile iz specifičnog direktorija našeg projekta:

<p align="center">
  <table width="100%">
    <tr>
      <td align="center" width="100%">
        <img src="https://github.com/user-attachments/assets/5f033d29-0b6f-4ad3-a433-0b26bdb46d1f" width="60%"/><br/>
        <small>Pokretanje cProfile-a</small>
      </td>
    </tr>
  </table>
</p>


***

### Primjer ručnog testiranja i profiliranja koda vezanog za kviz

**Problem:**  Ručnim testiranjem različitih scenarija utvrdili smo da kviz nije moguće pokrenuti ukoliko backend server nije aktivan. S druge strane, kada je server uključen, AI_Tutor ima poteškoće s pravilnim odgovaranjem na postavljena pitanja. Problematični dio koda, koji uzrokuje ove poteškoće, prikazan je na sljedećoj slici:
<p align="center">
  <table width="100%">
    <tr>
      <td align="center" width="50%">
        <img src="https://github.com/user-attachments/assets/3458c625-03b3-4842-b31e-0d940599753d" width="90%"/><br/>
        <small>Problematični dio koda kviza</small>
      </td>
      <td align="center" width="50%">
        <img src="https://github.com/user-attachments/assets/5552d90c-db79-432c-80b6-2d068b47d97e" width="90%"/><br/>
        <small>Ispravljena funkcija – rješenje</small>
      </td>
    </tr>
  </table>
</p>


Višesatnim istraživanjima i konzultacijama smo došli do rješenja s kojim radi u isto vrijeme i kviz i generiranje odgovora.


