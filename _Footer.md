Naša aplikacija puštena je u pogon na web platformama koje omogućuje izradu i posluživanje aplikacija te su potpuno besplatna rješenja. Za frontend smo koristili vercel, dok smo za backend koristili render. 

# **Postavljanje frontenda na Vercel**
Odlaskom na https://vercel.com/new dolazimo na stranicu za kreiranje novog projekta. Za kreiranje projekta dovoljno je odabrati opciju “Continue with GitHub”.
![image](https://github.com/user-attachments/assets/e945d7e9-29fe-44ff-9a21-37b8e7c2d75c)


Nakon prijave, prikazat će se popis svih GitHub repozitorija povezanih s vašim računom:

![image](https://github.com/user-attachments/assets/a3ca0510-b47c-4720-9600-04420b0c5719)

Odaberite ime repozitorija (u našem slučaju: Pierogi).
Na sljedećoj stranici pojavit će se nekoliko polja:
Project Name – ime kojim će se deployana aplikacija zvati.
Framework Preset – izbor programskog okvira (framework).
Root Directory – putanja do glavne mape projekta.
Za naše postavke:
Ime projekta je pierogi.
Odabrali smo Vite kao framework.
Root direktorij je postavljen na IzvorniKod/frontend/classMate, kako je prikazano na slici:

![image](https://github.com/user-attachments/assets/7401e6ef-8ce7-4539-8f1f-b614b041a3ca)

Nakon otprilike 30 sekundi, prikazuje se okvir koji potvrđuje uspješno postavljanje aplikacije. 

![image](https://github.com/user-attachments/assets/31a07d41-416c-4524-9d15-778b933f7305)

Naš frontend je sada dostupan na mreži.


# **Postavljanje backenda na Render**

Backend aplikaciju deployali smo putem platforme [Render](https://render.com/). Postupak je sličan kao i kod Vercela. Prvo je potrebno povezati GitHub račun s Render platformom.

![image](https://github.com/user-attachments/assets/721a7938-2379-4959-ac71-34e2c2310579)

Nakon prijave, pod opcijom Service Type odaberite Web Services:

![image](https://github.com/user-attachments/assets/033ea90f-4c99-465a-a730-8d3a63e3e76c)

Povežite GitHub repozitorij i na sljedećoj stranici unesite osnovne podatke:
Project Name – naziv projekta.
Language – odabrali smo Docker, jer se u glavnoj grani repozitorija nalazi Dockerfile za kontenjerizaciju i pokretanje aplikacije.
Branch – postavite na main.
Root Directory – ostavite prazno.
Ovako izgleda konfiguracija za ovaj korak:

![image](https://github.com/user-attachments/assets/f571733d-ee4e-4075-a409-10fc180a9077)

Nakon što Render završi proces postavljanja, prikazuje se sljedeći ekran koji potvrđuje da je backend aplikacija uspješno puštena u pogon.

![image](https://github.com/user-attachments/assets/6f779ba6-66bf-402b-b197-1a80db010fd2)
