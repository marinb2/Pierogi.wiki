# Plan rada
![Product Launch Roadmap2](https://github.com/user-attachments/assets/f2fe45bb-4c3f-43cb-af27-89d2b33455dc)

# Dnevnik sastajanja

### **#1 Sastanak**

Datum sastanka: 21. listopada 2024. (Online na diskordu)

Trajanje: 30min

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Jeličić Lovre, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić 

Tema sastanka: Podjela uloga, imenovanje aplikacije, dogovor oko dokumentacije, plan razvoja aplikacije


1. Podjela uloga

    Brkić Marin – Backend (Team Lead)<br>
    Jeličić Lovre – Backend/Baze podataka<br>
    Bošković Marin – Backend<br>

    Gabrić Grga – Dokumentacija<br>

    Lovrić Leonarda – UI/UX/Frontend/Dokumentacija<br>
    Kuzmanić Roko – Frontend<br>
    Sulić Mislav Luka – Frontend<br>

2. Ime aplikacije
	- "ClassMate" –> Digitalni školski sustav za upravljanje i komunikaciju
3. Dokumentacija

	- Preuzimanje dokumentacije: Grga i Leonarda će preuzeti odgovornost za vođenje dokumentacije, dok će ostali članovi tima pratiti i po potrebi dodavati ili predlagati nove informacije.
	- Referentne dokumentacije: Koristit ćemo dokumentacije iz prethodnih projekata kao smjernice i vodilje za izradu nove 	  	 	  dokumentacije

4. Daljnji plan

	- Sastanak: Sljedeći sastanak, srijeda 23.10. nakon labosa, daljnji dogovori/skec wireframe-a
	- Rokovi: Do srijede, 30.10. cilj je imati dovršen wireframe (frontend tim) i arhitekturu (backend tim)

-------------------------------------------------------------------------------------------------------

### **#2.0 Sastanak**


Datum sastanka: 23. listopada 2024 (Labos sa asistentom)

Trajanje: 25min

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Jeličić Lovre, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić 

Teme sastanka i zaključci: 


1. Instrukcija voditelju grupe od strane asistenta da se u projekt uključi malo aspekata "project managementa"

2. Pitanja i diskusija oko zadatka:
	- Radimo primarno za jednu školu ali sa opcijom da ih se više doda naknadno (bolje više nego jednu, ali još bolje jednu konkretno nego više škola pa loše)
	- Umjesto @skole.hr, koristit ćemo @fer.hr i gmail.com za verifikaciju i obavijesti radi jednostavnosti
	- Najavljeni problemi sa slaganjem rasporeda
	- Za inicijalno punjenje baze ravnatelj šalje listu djelatnika


3. Dogovor za sastanak u utorak 29.10. sa asistentom


-------------------------------------------------------------------------------------------------------


### **#2.1 Sastanak**


Datum sastanka: 23. listopada 2024. (Odma nakon sastanaka sa asistentom)

Trajanje: 50 min

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Jeličić Lovre, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić 

Teme sastanka i zaključci:


1. Dogovaranje oko izgleda i nekih funkcija aplikacije:
	- Djelatnici škole će osim login podataka u prozoru za prijavu/registraciju imati i polja za odabir škole u koju se prijavljuju i za koju poziciju (nastavnik, satničar…)
	- Na homepage-u biti će izbornik, raspored(različit od osobe do osobe), prognoza i obavijesti (npr. za terensku nastavu)
	- Ako nema zadnjeg sata, profesor šalje obavijest razredu a predmet ostaje vidljiv u rasporedu
	- Zahtjevi za potvrde: u zasebnom tabu, vrsta potvrde se bira u padajućem izborniku, studentska služba odobrava zahtjev, potvrda stiže na mail u obliku pdf-a
	- Poruke: automatski dodane grupe za cijeli razred sa i bez profesor, opcija započinjanja zasebni razgovora između učenika. Izgled jako inspiriran whatsuppom
	- Satničar će imati padajući izbornik tako da može vidjeti svačiji raspored. Odobrava raspored koji slaže agoritam.
	- Profesor ima statistike razreda prikazane grafom (npr. koliko ljudi je otvorilo neke materijale i sl.)
	- Ravnatelj ima opciju slati poruke na razini škole, nema homepage kao što imaju ostali djelatnici
	- upute za dokazak do mjesta terenske nastave će dolaziti u obliku google maps linka u mailu

2. Spomenuto ali još ništa nije odlučeno:
	- bolovanja profesora i izmjene rasporeda koje idu uz to
	- prikaz terenske nastave u rasporedu
	 
3. Dogovoren sastanak za backend dio tima u petak 25.10.2024. u 16:00 na diskordu, idući sastanak sa asistentom je iznimno u utorak 20.10.2024. umjesto u srijedu


-------------------------------------------------------------------------------------------------------

### **#3. Sastanak**

Datum sastanka: 25. listopada 2024. (Online na diskordu)

Trajanje: 1 sat

Prisustvovali: Brkić Marin, Jeličić Lovre,  Bošković Marin

Teme sastanka i zaključci:

1. Napravljena baza - prvo izdanje jako podložno promjenama

2. Uređena arhitektura
2.1 Pregled glavne strukture direktorija
   - src/main/java/com/classmate: Glavni direktorij s izvornim kodom aplikacije.
   - com/classmate: Osnovni package aplikacije.
2.2 Opis ključnih paketa:
   - config: Sadrži konfiguracijske klase (sigurnost, baza podataka).
   - controller: REST kontroleri za API endpointove, ključni za komunikaciju s frontendom
   - model: Entiteti koji predstavljaju podatke iz baze. Npr Student 
   - repository: Klase za pristup podacima (čitanje, ažuriranje itd.), nasljeđuju JpaRepository ili CrudRepository.
   - service: Poslovna logika, posrednici između kontrolera i repozitorija i omogućuju obradu podataka prije nego što ih se pošalje ili preuzme iz baze.  Primjer bi bila klasa StudentService, koja sadrži metode za rad s podacima o studentima.

2.3 Pojedinačne važne datoteke

   - ClassMateApplication.java: Glavna klasa aplikacije s anotacijom @SpringBootApplication, koristi se za pokretanje aplikacije.
   - resources/application.properties: Postavke konfiguracije – baza podataka, port aplikacije, i ostalo.

-------------------------------------------------------------------------------------------------------
### **#4. Sastanak**

Datum sastanka: 6. studenog 2024. 

Trajanje: 30min

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić (svi osim Lovre)

Teme sastanka i zaključci:

1. Napravili i demonstrirali google authentication - (samo funkcionalnost bez izgleda). Odlučeno da ćemo se prijavljivati samo google-om

2. Registracija u sustav i odabir uloga će biti predstavljena kao jedna funkcionalnost za provjeru napretka 

3. U UC2 sekvencijski dijagram treba dodati "Google" stupac. Jedan od ostala 2 sekvencijska zamjeniti nekim težim

4. Treba implementirati dijagram arhitekture sustava i napisati kratki opis istog

5. "Odobren" izgled stranice homepage-a, obavijesti i razgovora

6. Daljni plan

	6.1 Treba odrediti izgled stranica za prijavu/registraciju i kalendar. 

	6.2 login treba raditi (komunicirati s bazom)

	6.3 Srediti dokumentaciju da bude sličnija template-u s githuba

	6.4 Dogovoren backend sastanak u petak online i dolazak na idući termin labosa


-------------------------------------------------------------------------------------------------------
### **#5. Sastanak**

Datum sastanka: 13. studenog 2024. 

Trajanje: 30min u sklopu labaratorijske vježbe

Prisustvovali: Brkić Marin, Jeličić Lovre, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić 
Teme sastanka i zaključci: Završiti dokumentaciju, spojiti formu za registraciju sa bazom podataka prije predaje u petak. 

-------------------------------------------------------------------------------------------------------

### **#6. Sastanak**

Datum sastanka: 18. studenog 2024. (Online na Discordu)

Trajanje: 45min

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Jeličić Lovre, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić

Teme sastanka i zaključci:  
- Pregled napretka (spajanje registracije i Google autentifikacije na bazu).  
- Plan za role-based pristup (admin, nastavnik, učenik).  
- Rješavanje problema sa deployem.

---

### **#7. Sastanak**

Datum sastanka: 28. studenog 2024. (Labos sa asistentom)

Trajanje: 30min

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić

Teme sastanka i zaključci:  
- Demonstrirane funkcionalnosti (prijava, registracija, početni kalendar).  
- Asistent predložio testiranje API-ja pomoću Postmana.  
- Plan:
  - Backend: Endpointovi za raspored.
  - Frontend: Optimizacija korisničkog sučelja za mobilne uređaje.

---

### **#8. Sastanak**

Datum sastanka: 15. prosinca 2024. (Online na Discordu)

Trajanje: 1 sat

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić

Teme sastanka i zaključci:  
- Kalendar prikazuje tjedni raspored s obavijestima.
- Napravljena funkcionalnost poruka.
- Plan za završetak testnih slučajeva i ažuriranje dokumentacije.

---

### **#9. Sastanak**

Datum sastanka: 3. siječnja 2025. (Online)

Trajanje: 30min

Prisustvovali: Brkić Marin, Gabrić Grga, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić

Teme sastanka i zaključci:  
- Demonstrirane sve funkcionalnosti aplikacije.
- Testiranje i popravljanje grešaka sa funkcionalnosti rasporeda.
- Plan za završetak sustava do 8. siječnja 2024.

---

### **#10. Sastanak**

Datum sastanka: 8. siječnja 2025. (Online na Discordu)

Trajanje: 1 sat

Prisustvovali: Bošković Marin, Brkić Marin, Gabrić Grga, Jeličić Lovre, Kuzmanić Roko, Lovrić Leonarda, Mislav Luka Sulić

Teme sastanka i zaključci:  
- Finalni pregled aplikacije i funkcionalnosti.
- Dogovor o izradi prezentacije i dodijeli zadataka.
- Završetak dokumentacije i testiranja u različitim okruženjima.


***
# Tablica aktivnosti 

|          **Komponente**          | **Bošković Marin** | **Brkić Marin** | **Gabrić Grga** | **Jeličić Lovre** | **Kuzmanić Roko** | **Lovrić Leonarda** | **Mislav Luka Sulić** |
|:--------------------------------:|:------------------:|:---------------:|:---------------:|:-----------------:|:-----------------:|:-------------------:|:---------------------:|
|       Upravljanje Projektom      |          5          |        20       |        0        |        0          |         0         |          15           |           2            |
|      Opis projektnog zadatka     |          0          |        0        |        10       |        0          |         0         |           2          |           0            |
|       Funkcionalni zahtjevi      |          3          |        0        |       0,5       |        0          |         0         |           6          |           0            |
|      Opis pojedinih obrazaca     |          0          |        0        |        0        |        0          |         0         |           6          |           0            |
|         Dijagram obrazaca        |          0          |        0        |        4        |        0          |         0         |           0          |           0            |
|      Sekvencijski dijagrami      |          0          |        0        |        7        |        0          |         0         |           0           |           0            |
|       Opis ostalih zahtjeva      |          0          |        0        |        0        |        0          |         0         |           2          |           0            |
|   Arhitektura i dizajn sustava   |          0          |        0        |        0        |        5          |         0         |           5          |           0            |
|           Baza podataka          |          0          |        10       |        0        |        10         |         0         |           0          |           0            |
|         Dijagram razreda         |          0          |        0        |       0,5       |        2          |         0         |           0          |           0            |
|          Dijagram stanja         |          0          |        0        |        0        |        0          |         0         |           0          |           0            |
|        Dijagram aktivnosti       |          0          |        0        |        0        |        0          |         0         |           1          |           1            |
|        Dijagram komponenti       |           0         |        0        |        7        |        0          |         0         |           0          |           0            |
|   Korištene tehnologije i alati  |          0          |        0        |        0        |        5          |         0         |           0          |           0            |
| Ispitivanje programskog rješenja |          0          |        10       |        0        |        0          |         0         |           2          |           0            |
|       Dijagram razmještaja       |           0         |        0        |        4        |        0          |         0         |           0          |           0            |
|     Upute za puštanje u pogon    |          0          |        0        |        0        |        0          |         0         |           5          |           0            |
|        Dnevnik sastajanja        |          0          |        0        |        4        |        0          |         0         |           5          |           0            |
|      Zaključak i budući rad      |         0           |        0        |        0        |        0          |         0         |           2          |           0            |
|         Popis literature         |          0          |        0        |        0        |        0          |         0         |           1         |           0            |
|    Razvoj aplikacije             |       60             |        80       |        0        |        50          |         60        |          5           |           54            |
|    Prezentacija         |          0          |        0        |        0        |        0          |         0         |           5         |           0            |

# Dijagram pregleda promjena
![Commits over time](https://github.com/user-attachments/assets/ff6745c4-b164-4ffa-a8df-b676d69c2ddb)


# Kjučni izazovi i rješenja
Tijekom rada na projektu suočili smo se s brojnim izazovima koji su zahtijevali timsku suradnju, kreativnost i predanost u njihovom rješavanju. Ključni izazovi uključivali su usklađivanje među članovima tima, tehničke poteškoće povezane s implementacijom i specifične probleme prilikom deployanja aplikacije na platformu Render.com.

* **Timski rad i usklađivanje**; Jedan od najvećih izazova bio je održavanje učinkovite komunikacije među članovima tima, s obzirom na različite obaveze i radne stilove. Iako je to u početku uzrokovalo određene nesporazume, uspjeli smo razviti jasan sustav komunikacije i redovite sastanke koji su omogućili bolje usklađivanje. Svaki član tima pokazao je odgovornost i poštovao zadane rokove, što je na kraju doprinijelo uspješnom završetku projekta.

* **Tehnički izazovi**; Jedan od glavnih tehničkih problema bio je povezan s deployanjem aplikacije na platformu Render.com. Tijekom tog procesa suočili smo se s poteškoćama poput konfiguracije okruženja, optimizacije performansi te kompatibilnosti određenih servisa. Iako je deployanje u početku bilo izazovno, uz dodatno istraživanje i timsku suradnju uspjeli smo uspješno riješiti sve prepreke te omogućiti stabilno i funkcionalno okruženje za našu aplikaciju.

* **Suradnja i završetak**; Na kraju, svi članovi tima pokazali su profesionalizam i predanost. Usprkos početnim izazovima, timska suradnja postala je ključna snaga našeg projekta. Svaki član doprinio je kvaliteti rješenja, što je rezultiralo uspješnim završetkom svih zadataka i zadovoljavanjem projektnih ciljeva.