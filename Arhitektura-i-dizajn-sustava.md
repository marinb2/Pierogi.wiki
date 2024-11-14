# Arhitektura sustava
## Opis Arhitekture
## Obrazloženje odabira arhitekture
## Organizacija sustava na visokoj razini
## Organizacija aplikacije
# Baza Podataka

Za potrebe naše aplikacije e-Školska komunikacija koristit ćemo relacijsku bazu podataka, koja svojom strukturom omogućuje jasno i učinkovito modeliranje osnovnih koncepata sustava s primjenom u stvarnom svijetu. Baza će se sastojati od tablica (relacija), pri čemu svaka tablica ima definirano ime i skup atributa koji opisuju njezine podatke. Glavna svrha baze podataka je osigurati brzu, pouzdanu pohranu, jednostavnu izmjenu i dohvat podataka za daljnju obradu i analizu. Struktura baze podataka naše aplikacije uključuje ključne entitete koji podržavaju sve potrebne funkcionalnosti za učinkovitu komunikaciju unutar školskog sustava. Oni su redom:


- OAuth_Tokens
- OAuth_Identities
- Notifications
- Certificates
- CertificateRequests
- Students
- Users
- Roles
- Schedule
- Subjects
- Programmes
- Resources
- ResourceEquipment
- Equipment
- Teachers
- StudyMaterials
- Stats
- UnavailableTimes

## Opis tablica

**OAuth_Tokens**  
Ovaj entitet pohranjuje OAuth tokene korisnika za autentifikaciju. Sadrži atribute: token_id, user_id, access_token, refresh_token, expires_at. Ovaj entitet je povezan vezom Many-to-One s entitetom Users preko atributa `user_id`.

| OAuth_Tokens       |           |                                      |
| ------------------ | --------- | ------------------------------------ |
| **token_id**           | INT       | jedinstveni identifikator tokena     |
| user_id            | INT       | ID korisnika                         |
| access_token       | VARCHAR   | kratkotrajni token                   |
| refresh_token      | VARCHAR   | token za obnovu                      |
| expires_at         | TIMESTAMP | datum isteka tokena                  |

**OAuth_Identities**  
Ovaj entitet pohranjuje identitete povezane s vanjskim OAuth pružateljima. Sadrži atribute: oauth_identity_id, user_id, provider, provider_user_id i created_at. Ovaj entitet je povezan vezom Many-to-One s entitetom Users preko atributa `user_id`.

| OAuth_Identities   |           |                                          |
| ------------------ | --------- | ---------------------------------------- |
| **oauth_identity_id**  | INT       | jedinstveni identifikator identiteta     |
| user_id            | INT       | ID korisnika                             |
| provider           | VARCHAR   | naziv pružatelja identiteta              |
| provider_user_id   | VARCHAR   | ID pružatelja identiteta                 |
| created_at         | TIMESTAMP | datum kreiranja                          |

**Notifications**  
Ovaj entitet pohranjuje obavijesti za korisnike. Sadrži atribute: notification_id, sender_id, recipient_id, content i sent_at. Ovaj entitet je povezan vezom Many-to-One s entitetom Users preko atributa `sender_id` i preko atributa `recipient_id`.

| Notifications      |           |                                        |
| ------------------ | --------- | -------------------------------------- |
| **notification_id**    | INT       | jedinstveni identifikator obavijesti   |
| sender_id          | INT       | ID pošiljatelja                        |
| recipient_id       | INT       | ID primatelja                          |
| content            | TEXT      | sadržaj obavijesti                     |
| sent_at            | TIMESTAMP | datum slanja obavijesti                |

**Certificates**  
Ovaj entitet sadrži informacije vezane za potvrde koje studenti posjeduju. Sadrži atribute: certificate_id, student_id, issued_by, issue_date i certificate_file_path. Ovaj entitet je povezan vezom Many-to-One s entitetom Students preko atributa `student_id` i vezom Many-to-One s entitetom Users preko atributa `issued_by`.

| Certificates            |           |                                       |
| ----------------------- | --------- | ------------------------------------- |
| **certificate_id**         | INT       | jedinstveni identifikator certifikata |
| student_id              | INT       | ID studenta                           |
| issued_by               | INT       | ID izdavatelja                        |
| issue_date              | TIMESTAMP | datum izdavanja certifikata           |
| certificate_file_path   | VARCHAR   | putanja do datoteke certifikata       |

**CertificateRequests**  
Ovaj entitet sadrži informacije o zahtjevima za certifikate. Sadrži atribute: request_id, student_id, status i request_date. Ovaj entitet je povezan vezom Many-to-One s entitetom Students preko atributa `student_id`.

| CertificateRequests     |           |                                          |
| ----------------------- | --------- | ---------------------------------------- |
| **request_id**            | INT       | jedinstveni identifikator zahtjeva      |
| student_id              | INT       | ID studenta                             |
| status                  | VARCHAR   | status zahtjeva                         |
| request_date            | TIMESTAMP | datum podnošenja zahtjeva               |

**Students**  
Ovaj entitet sadrži informacije o studentima. Sadrži atribute: student_id, program_id i year_of_enrollment. Ovaj entitet je povezan vezom Many-to-One s entitetom Programmes preko atributa `program_id` , vezom One-To-Many s entitetom Certificates preko atributa `student_id` te vezom Many-To-One s entitetom StudyMaterials preko atributa 'student_id'.

| Students             |     |                                    |
| -------------------- | --- | ---------------------------------- |
| **student_id**          | INT | jedinstveni identifikator studenta |
| program_id           | INT | ID programa                        |
| year_of_enrollment   | INT | godina upisa                       |

**Users**  
Ovaj entitet sadrži sve važne informacije o korisnicima aplikacije. Sadrži atribute: user_id, username, role_id, e-mail i created_at. Ovaj entitet je povezan vezom One-to-Many s entitetima Notifications, OAuth_Tokens i OAuth_Identities preko atributa `user_id`, vezom Many-to-One s entitetom Roles preko atributa `role_id`, te vezama One-to-Many s entitetima Certificates, Teachers, Students i Stats preko atributa `user_id`.

| Users       |           |                                     |
| ----------- | --------- | ----------------------------------- |
| **user_id**    | INT       | jedinstveni identifikator korisnika |
| username    | VARCHAR   | korisničko ime korisnika            |
| role_id     | INT       | ID uloge korisnika                  |
| email       | VARCHAR   | e-mail adresa korisnika             |
| created_at  | TIMESTAMP | datum kreiranja korisnika           |

**Roles**  
Ovaj entitet sadrži informacije o ulogama unutar sustava. Sadrži atribute: role_id i role_name. Ovaj entitet je povezan vezom One-to-Many s entitetom Users preko atributa `role_id`.

| Roles      |         |                                 |
| ---------- | ------- | ------------------------------- |
| **role_id**    | INT     | jedinstveni identifikator uloge |
| role_name  | VARCHAR | naziv uloge                     |

**Schedule**  
Ovaj entitet pohranjuje informacije o rasporedu aktivnosti. Sadrži atribute: schedule_id, subject_id, teacher_id, room_id, date, start_time i end_time. Ovaj entitet je povezan vezama Many-to-One s entitetima Subjects, Teachers i Resources preko atributa `subject_id`, `teacher_id` i `room_id`.

| Schedule     |      |                                     |
| ------------ | ---- | ----------------------------------- |
| **schedule_id**  | INT  | jedinstveni identifikator rasporeda |
| subject_id   | INT  | ID predmeta                         |
| teacher_id   | INT  | ID nastavnika                       |
| room_id      | INT  | ID sobe                             |
| date         | DATE | datum aktivnosti                    |
| start_time   | TIME | vrijeme početka                     |
| end_time     | TIME | vrijeme završetka                   |

**Subjects**  
Ovaj entitet sadrži informacije o predmetima unutar sustava. Sadrži atribute: subject_id, subject_name, program_id i group_material_access. Ovaj entitet je povezan vezom Many-to-One s entitetom Programmes preko atributa `program_id` i vezom One-to-Many s entitetima Schedule i Teachers preko atributa `subject_id`.

| Subjects                |         |                                        |
| ----------------------- | ------- | -------------------------------------- |
| **subject_id**              | INT     | jedinstveni identifikator predmeta     |
| subject_name            | VARCHAR | naziv predmeta                         |
| program_id              | INT     | ID programa                            |
| group_material_access   | BOOLEAN | dozvola za grupni pristup materijalima |

**Programmes**  
Ovaj entitet sadrži informacije o mogućim smjerovima unutar obrazovne ustanove. Sadrži atribute: program_id, program_name. Ovaj entitet je povezan vezom One-to-Many s entitetom Subjects preko atributa `program_id`.

| Programmes       |           |                                     |
| ---------------- | --------- | ----------------------------------- |
| **program_id**      | INT       | jedinstveni identifikator programa  |
| program_name     | VARCHAR   | naziv programa                      |

**Resources**  
Ovaj entitet sadrži informacije o prostorijama unutar ustanove. Sadrži atribute: room_id, room_name, capacity i equipment_needed. Ovaj entitet je povezan vezom One-to-Many s entitetima Schedule i ResourceEquipment preko atributa `room_id`.

| Resources        |           |                                      |
| ---------------- | --------- | ------------------------------------ |
| **room_id**        | INT       | jedinstveni identifikator prostorije |
| room_name        | VARCHAR   | ime prostorije                       |
| capacity         | INT       | kapacitet prostorije                 |
| equipment_needed | VARCHAR   | potrebna oprema                      |

**ResourceEquipment**  
Ovaj entitet služi za povezivanje resursa s opremom koja se nalazi u njima. Sadrži atribute: room_id i equipment_id.  Ovaj entitet je povezan vezama Many-to-One s entitetima Resources i Equipment preko atributa `room_id` i `equipment_id`.

| ResourceEquipment |         |                                      |
| ----------------- | ------- | ------------------------------------ |
| **room_id**          | INT     | jedinstveni identifikator prostorije |
| equipment_id      | INT     | ID opreme                            |

**Equipment**  
Ovaj entitet sadrži informacije o opremi koja može ili ne mora biti dostupna unutar neke prostorije. Sadrži atribute: equipment_id i equipment_name. Ovaj entitet je povezan vezom One-to-Many s entitetom ResourceEquipment preko atributa `equipment_id`.

| Equipment         |           |                                      |
| ----------------- | --------- | ------------------------------------ |
| **equipment_id**      | INT       | jedinstveni identifikator opreme    |
| equipment_name    | VARCHAR   | naziv opreme                        |


**Teachers**  
Ovaj entitet sadrži podatke o profesorima u obrazovnoj ustanovi. Sadrži atribute: teacher_id. On je pokazni entitet na entitet UnavailableTimes. Ovaj entitet je povezan vezom One-to-Many s entitetom Schedule i s entitetom UnavailableTimes preko atributa `teacher_id`. Povezan je i s Many-To-One vezom s entitetom Users preko atributa `teacher_id`.

| Teachers          |           |                                      |
| ----------------- | --------- | ------------------------------------ |
| **teacher_id**       | INT       | jedinstveni identifikator nastavnika |


**StudyMaterials**  
Ovaj entitet sadrži informacije o materijalima za učenje nekog predmeta. Sadrži atribute: material_id, subject_id, content_url i upload_date. Ovaj entitet je povezan vezom Many-to-One s entitetom Subjects preko atributa `subject_id` i vezom One-To-Many s entitetom Stats preko atributa `material_id`.

| StudyMaterials    |           |                                          |
| ----------------- | --------- | ---------------------------------------- |
| **material_id**      | INT       | jedinstveni identifikator materijala     |
| subject_id        | INT       | ID predmeta                              |
| content_url       | VARCHAR   | naziv materijala                         |
| upload_date       | TIMESTAMP | datum dodavanja materijala               |

**Stats**  
Ovaj entitet sadrži statističke informacije vezane za neki predmet ili ocjene nekog učenika. Sadrži atribute: view_id, material_id, user_id, view_date. Ovaj entitet povezan je vezom Many-To-One s entitetima StudyMaterials i Users preko atributa `material_id` i `user_id` .

| Stats             |           |                                      |
| ----------------- | --------- | ------------------------------------ |
| **view_id**          | INT       | jedinstveni identifikator statistike |
| material_id       | INT       | id predmeta                          |
| user_id           | INT       | id korisnika                         |
| view_date         | TIMESTAMP | datum kreiranja                      |

**UnavailableTimes**  
Ovaj entitet sadrži informacije o vremenskim intervalima kada resursi ili nastavnici nisu dostupni. Sadrži atribute: teacher_id, unavailable_date, start_time, end_time.  Ovaj entitet je povezan vezama Many-to-One s entitetom Teachers preko atributa `teacher_id`.

| UnavailableTimes  |           |                                          |
| ----------------- | --------- | ---------------------------------------- |
| **teacher_id**      | INT       | ID nastavnika                            |
| unavailable_date  | DATE      | datum nemogućnosti obavljanja            |
| start_time        | TIME      | vrijeme početka                          |
| end_time          | TIME      | vrijeme završetka                        |


## Dijagram baze podataka

[ClassMate_arhitektura (4).pdf](https://github.com/user-attachments/files/17739406/ClassMate_arhitektura.4.pdf)
