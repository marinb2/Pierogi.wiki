## Funkcionalni zahtjevi

Glavni sudionici školskog sustava uključuju učenike, nastavnike i administratore, ali postoje i druge ključne uloge, kao što su ravnatelj, satničar i djelatnici učeničke službe, koji također igraju važnu ulogu u funkcioniranju škole.
Učenici su krajnji korisnici sustava, koristeći aplikaciju za praćenje svojih školskih obaveza, rasporeda i zadataka. Nastavnici upravljaju nastavnim materijalima koje učenici mogu vidjeti ukoliko idu na taj predmet, dok administratori osiguravaju neometano funkcioniranje cijelog sustava, nadzirući korisničke račune i postavke.
Ravnatelj je odgovoran za nadzor nad izdanim potvrdama za učenike koje  učenička služba izdaje učenicima po zahtjevu u PDF formatu. Satničar pregledava raspored predavanja učenika i nastavnika i dostupnost prostorija i ostalih školskih resursi kako bi se sve odvijalo bez zastoja.

**Sudionici:**
* Učenik
* Nastavnik
* Ravnatelj
* Satničar
* Djelatnik učeničke službe
* Administrator sustava

### Aktori i njihovi funkcionalni zahtjevi:

**Nastavnik može:**
* Registrirati se u sustav
* Prijaviti se u sustav
* Odabrati predmet koji predaje
* Odrediti vrijeme u tjednu kada nije u mogućnosti držati predavanje
* Objaviti nastavne materijale za neku grupu
* Pratiti se statistiku pregleda i pristupa svim nastavnim materijalima
* Pregledati raspored svojih predavanja
* Poslati obavijest grupi
* Poslati privatnu bilo kojem računu ili grupnu poruku (npr. razredu)
* Vidjeti vremensku prognozu za grad u kojem se škola nalazi

**Učenik može:**
* Registrirati se u sustav
* Prijaviti se u sustav
* Izabrati nastavni smjer
* Pregledati svoj raspored (termine i lokacije) predavanja
* Dobiti Google maps uputu do lokacije terenske nastave/stručne prakse (koja je u njegovom rasporedu na isti način kao i predavanje)
* Poslati privatnu bilo kojem računu ili grupnu poruku (npr. razredu)
* Vidjeti vremensku prognozu za grad u kojem se škola nalazi

**Satničar može:**
* Registrirati se u sustav
* Prijaviti se u sustav
* Pregledati rasporede učenika i nastavnika
* Poslati privatnu bilo kojem računu
* Vidjeti vremensku prognozu za grad u kojem se škola nalazi

**Ravnatelj može:**
* Registrirati se u sustav
* Prijaviti se u sustav
* Pregledati analitike o izdanim potvrdama učenicima
* Poslati privatnu bilo kojem računu
* Vidjeti vremensku prognozu za grad u kojem se škola nalazi

**Djelatnik učeničke službe može:**
* Registrirati se u sustav
* Prijaviti se u sustav
* Poslati traženu potvrdu u obliku PDF dokumenta učeniku putem e-maila
* Pregledati analitike o izdanim potvrdama učenicima
* Poslati privatnu bilo kojem računu
* Vidjeti vremensku prognozu za grad u kojem se škola nalazi

**Administrator može:**
* Registrirati se u sustav
* Prijaviti se u sustav
* Pregledati/obrisati/izmjeniti sve korisničke račune
* Poslati privatnu bilo kojem računu
* Vidjeti vremensku prognozu za grad u kojem se škola nalazi

**Baza podataka:**
* Pohranjuje sve podatke o učenicima i njihovim školskim aktivnostima
* Pohranjuje sve potrebne podatke o nastavnicima i rasporedima
* Pohranjuje podatke o resursima škole

***
### Dijagrami obrazaca uporabe

Dijagram obrasca uporabe, funkcionalnost korisnika i učenika

- ![korisnik i ucenik_page-0001](https://github.com/user-attachments/assets/90c29db5-71af-463a-9a9b-15a1dbe4d9c0)


Dijagram obrasca uporabe, funkcionalnost nastavnika

- ![nastavnik_page-0001](https://github.com/user-attachments/assets/72923291-22e9-4024-b335-5f0322901ae5)


Dijagram obrasca uporabe, funkcionalnost satničara i ravnatelja

- ![satnicar i ravnatelj_page-0001](https://github.com/user-attachments/assets/5a705e29-d970-446c-81d5-77a8872cc148)




***

### Sekvencijski dijagrami

UC2 - Učenik pokreće proces prijave u sustav putem web aplikacije, koja prikazuje prozor za unos podataka za prijavu. Nakon toga učenik unosi svoje podatke za prijavu, koje web aplikacija zatim šalje Google serveru na autentifikaciju. Server obrađuje podatke i vraća odgovor o uspješnosti autentifikacije. Ako je potvrđena, web aplikacija provjerava valjanost podataka u bazi podataka. Ako autentifikacija nije uspijela, učeniku se ispisuje odgovarajuća poruka i vraća ga na ponovni upis podataka. Ako je autentifikacija uspješna i podaci su provjereni s bazom, učenik se usmjerava na početnu stranicu sustava (uspješna prijava u sustav). U slučaju uspješne autentifikacije i nepotvrđenosti podataka od strane baze, učenika se vraća na ponovni upis podataka i dodatno obavještava učenika o mogućnosti registracije (jer još nije u bazi).

- ![UC2 SEKVENCIJSKI](https://github.com/user-attachments/assets/5bd31b7c-5294-4b14-ba1d-0bfea5fefff4)

UC6 - Nastavnik traži prikaz materijala, web aplikacija šalje zahtjev bazi podataka koja vraća popis dostupnih materijala, a aplikacija ih prikazuje nastavniku. Nastavnik odabire određeni materijal, a web aplikacija prikazuje informacije o tom materijalu. Zatim nastavnik traži prikaz statistike, web aplikacija šalje zahtjev bazi za statistiku odabranog materijala, baza vraća statistiku, a aplikacija prikazuje grafikon statistike nastavniku

- ![UC6 SEKVENCIJSKI_page-0001](https://github.com/user-attachments/assets/5ba365d5-da79-49f2-a0d0-5b9d0398357f)

UC16 - Admin traži prikaz korisničkog računa, koji web aplikacija dohvaća iu baze i prikazuje adminu. Zatim admin otvara izbornik opcija upravljanja računom, koji web aplikacija prikazuje. Odabire brisanje korisničkog računa, web aplikacija šalje naredbu bazi da makne odabrani račun iz baze. Baza briše račun i vraća potvrdu web aplikaciji, koja zatim administratoru prikazuje poruku obavještavajući ga o uspječnom brisanju računa.

- ![UC16 SEKVENCIJSKI_page-0001](https://github.com/user-attachments/assets/3d511ce4-b82b-4eb3-8ea5-180a9d1b0fb2)




