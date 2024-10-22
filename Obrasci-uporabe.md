## Opis obrazaca uporabe

### UC1 - Registracija korisnika u sustav
* Glavni sudionici: učenik/nastavnik/ravnatelj/satničar/djelatnik učeničke službe/administrator sustava  
* Cilj: Registrirati korisnika u sustav i pridijeliti mu ispravnu ulogu.  
* Sudionici: Baza podataka  
* Preduvjet: Korisnik nema prethodno registriran korisnički račun.  
* Opis osnovnog tijeka:  
   1. Korisnik unosi osobne podatke, adresu elektroničke pošte i lozinku.  
   2. Korisnik bira školu u sustavu u koju se želi registrirati i ulogu koju vrši u školskom sustavu.  
   3. Ovisno o ulozi, korisniku se pridjeljuju određena prava i dolazi na sučelje aplikacije koje odgovara njegovoj ulozi.

### UC2 - Prijava korisnika u sustav
* Glavni sudionici: učenik/nastavnik/ravnatelj/satničar/djelatnik učeničke službe/administrator sustava  
* Cilj: Prijaviti korisnika u sustav i prikazati mu sučelje koje odgovara njegovoj ulozi.  
* Sudionici: Baza podataka  
* Preduvjet: Korisnik ima prethodno registriran korisnički račun.  
* Opis osnovnog tijeka:  
   1. Korisnik unosi adresu elektroničke pošte i lozinku.  
   2. Prikazuje mu se sučelje aplikacije koje odgovara njegovoj ulozi.  
* Opis mogućih odstupanja:  
   - Ukoliko je lozinka netočna, sustav javlja grešku te upućuje korisnika da se javi administratoru sustava.

### UC3 - Nastavnik određuje vrijeme kada nije dostupan
* Glavni sudionik: nastavnik  
* Cilj: Omogućiti nastavniku da odabere vrijeme u tjednu kada nije u mogućnosti držati predavanje.  
* Sudionici: Baza podataka  
* Preduvjet: Nastavnik nije prethodno odredio vrijeme kada nije dostupan.  
* Opis osnovnog tijeka:  
   1. Nastavnik unosi vrijeme u tjednu kada nije dostupan u sučelju i sprema promjene.

### UC4 - Nastavnik bira koji predmet predaje
* Glavni sudionik: nastavnik  
* Cilj: Ispravno kategorizirati nastavnika u grupe i pridodati ga resursima škole.  
* Sudionici: Baza podataka  
* Preduvjet: Nastavnik nije prethodno izabrao predmet koji predaje.  
* Opis osnovnog tijeka:  
   1. Nastavnik bira predmet koji predaje iz liste predmeta koji se predaju u školi i sprema promjene.

### UC5 - Nastavnik objavljuje materijale za svoj predmet
* Glavni sudionik: nastavnik  
* Cilj: Objaviti materijale koji će biti dostupni svim učenicima koji pohađaju njegov predmet.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. U sučelju odabire opciju za objavljivanje materijala.  
   2. Otvara mu se skočni prozor iz kojeg odabire datoteke za prijenos.  
   3. Nakon prijenosa, materijali su dostupni u sustavu, a nastavnik može dodati dodatne datoteke.

### UC6 - Nastavnik pregledava statistiku pregleda i pristupa nastavnim materijalima
* Glavni sudionik: nastavnik  
* Cilj: Vidjeti koliko su učenici aktivni i pregledavaju li potrebne materijale.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Nastavnik odabire materijal za koji želi pregledati statistiku.  
   2. Otvara mu se sučelje s prikazom grafikona koji prikazuju pregled i pristup materijalima.

### UC7 - Korisnik pregledava svoj raspored
* Glavni sudionici: nastavnik/učenik  
* Cilj: Omogućiti korisnicima bolju organizaciju obaveza.  
* Sudionici: Baza podataka  
* Preduvjet: Odabran predmet kojeg predaje nastavnik (UC4) i odabran smjer za učenika (UC11).  
* Opis osnovnog tijeka:  
   1. Korisniku se prikazuje tablični pregled tjednog rasporeda, uključujući nazive aktivnosti, vrijeme i mjesto održavanja.

### UC8 - Korisnik šalje obavijest grupi (razredu)
* Glavni sudionici: učenik/nastavnik  
* Cilj: Omogućiti slanje obavijesti cijeloj grupi (razredu) u sklopu sustava.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Korisnik odabire opciju za slanje obavijesti grupi i unosi poruku.  
   2. Obavijest se automatski dostavlja svim članovima grupe.

### UC9 - Korisnik šalje privatnu poruku drugom korisniku
* Glavni sudionici: učenik/nastavnik/ravnatelj/satničar/djelatnik učeničke službe/administrator sustava  
* Cilj: Omogućiti privatnu komunikaciju između korisnika unutar sustava.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Korisnik odabire opciju za slanje privatne poruke, upisuje primatelja i sadržaj poruke.  
   2. Poruka se šalje i prikazuje u privatnom sandučiću primatelja.

### UC10 - Korisnik vidi vremensku prognozu za grad u kojem se škola nalazi
* Glavni sudionici: učenik/nastavnik/ravnatelj/satničar/djelatnik učeničke službe/administrator sustava  
* Cilj: Omogućiti korisnicima pregled vremenske prognoze za školu.  
* Sudionici: API za vremensku prognozu, baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Korisnik otvara stranicu s vremenskom prognozom i automatski mu se prikazuje trenutna prognoza za grad u kojem se nalazi škola.

### UC11 - Učenik bira nastavni smjer
* Glavni sudionik: učenik  
* Cilj: Odabrati smjer koji učenik želi pohađati tijekom svog obrazovanja.  
* Sudionici: Baza podataka  
* Preduvjet: Učenik nije prethodno izabrao smjer.  
* Opis osnovnog tijeka:  
   1. Učenik bira nastavni smjer iz ponuđene liste smjerova unutar sustava.  
   2. Nakon odabira, podaci o smjeru se spremaju u sustav.

### UC12 - Učenik dobiva Google maps uputu do lokacije terenske nastave/stručne prakse
* Glavni sudionik: učenik  
* Cilj: Omogućiti učeniku da dobije upute za dolazak na terensku nastavu ili stručnu praksu.  
* Sudionici: Google Maps API, baza podataka  
* Preduvjet: Definirana lokacija terenske nastave ili stručne prakse.  
* Opis osnovnog tijeka:  
   1. Učenik otvara opciju za prikaz lokacije.  
   2. Sustav automatski otvara Google Maps s uputama do lokacije.

### UC13 - Satničar pregledava rasporede učenika i nastavnika
* Glavni sudionik: satničar  
* Cilj: Pregledati i upravljati rasporedima učenika i nastavnika.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Satničar odabire opciju za pregled rasporeda.  
   2. Prikazuje mu se tablični pregled rasporeda učenika i nastavnika, s mogućnošću izmjena.

### UC14 - Korisnik pregledava analitike o izdanim potvrdama učenicima  
* Glavni sudionici: ravnatelj/djelatnik učeničke službe  
* Cilj: Pregledati podatke o izdanim potvrdama učenicima.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Korisnik otvara sučelje za pregled analitika.  
   2. Prikazuju mu se podaci o izdanim potvrdama, uključujući broj izdanih potvrda i detalje o svakom učeniku.

### UC15 - Djelatnik učeničke službe šalje zatraženu potvrdu učeniku  
* Glavni sudionik: djelatnik učeničke službe  
* Cilj: Izdati učeniku traženu potvrdu.  
* Sudionici: Baza podataka  
* Preduvjet: Učenik je privatnom porukom zatražio neku potvrdu od učeničke službe (UC9).  
* Opis osnovnog tijeka:  
   1. Djelatnik učeničke službe pregledava zahtjev i odabire vrstu potvrde.
   2. Odabrana se potvrda u PDF formatu automatski pošalje učeniku na e-mail adresu.

### UC16 - Administrator upravlja korisničkim računima  
* Glavni sudionik: administrator sustava  
* Cilj: Upravljati korisničkim računima unutar sustava.  
* Sudionici: Baza podataka  
* Preduvjet: nema  
* Opis osnovnog tijeka:  
   1. Administrator otvara sučelje za upravljanje korisničkim računima.  
   2. Može dodavati, mijenjati ili brisati korisničke račune prema potrebi.
