# Opis Arhitekture

* Za naš sustav odabrali smo arhitektonski stil klijent-poslužitelj. To omogućuje relativno jednostavnu izvedbu i čuvanje svih korisničkih podataka na jednom mjestu. 
* Sustav se sastoji od tri podsustava: 
  * frontenda - izveden kao single page aplikacija(SPA) koji pruža korisničko sučelje u internetskom pregledniku i putem HTTP zahtjeva komunicira s 
                backendom.
  * backenda - prima korisničke zahtjeve, obrađuje ih i šalje odgovore u obliku podataka spremljenih u JSON formatu. Pritom može pristupati bazi podataka    
               i upisivati, brisati, čitati ili mijenjati podatke.
  * relacijske baze podataka - Služi kao spremište svih podataka važnih za rad sustava. Implementira integritetska ograničenja koja osiguravaju 
                               smislenost spremljenog stanja sustava.
  Aplikacija će biti postavljena na cloud platformu Render. Render je odabran jer omogućuje besplatno posluživanje malih aplikacija ovog tipa. Render ne 
  podržava nativno aplikacije u Java Spring frameworku pa će frontend i backend biti pokretani pomoću dva docker kontenjera.
* Spremišta podataka: podaci se spremaju u H2 relacijsku bazu podataka. H2 je in-memory baza što omogućuje lakše testiranje tijekom razvoja(ponovnim 
  pokretanjem aplikacije baza se prazni jer nije spremljena u trajnoj memoriji). Produkcijska verzija aplikacije koristiti će perzistentu bazu podataka,  
  čime će korisnički podaci biti sačuvani u slučaju pada sustava ili resetiranja.
* Mrežni protokoli: 




Sustav se sastoji od tri dijela: 
* frontenda izveden kao single page aplikacija(SPA) 
* backenda 
* relacijske baze podataka

Pri izradi backenda korišten je Java Spring.

Backend se sastoji od tri sloja:
* Kontroler - Prima GET i POST zahtjeve od klijentske strane te poziva odgovarajuće metode servisa.
* Servis - Implementira poslovna pravila. Po potrebi zahtjeva dohvaćanje ili spremanje podataka pozivima metoda repozitorija.
* Repozitorij - Služi kao sučelje za interakciju sa bazom podataka.

Za frontend je korišten JavaScript framework React i Material UI biblioteka komponenti. Korištenje Reacta omogućuje izradu frontenda u obliku single page aplikacije što poboljšava performanse. Smanjuje se broj zahtjeva prema serverskoj strani. React koristi virtualni DOM što omogućuje učinkovitije iscrtavanje stranica u internetskom pregledniku.

Baza podataka generira se pomoću Springa prema modelu zadanom Java klasama u direktoriju backend/model.



# Baza podataka

Sustav koristi relacijsku bazu podataka H2. Baza podataka sastoji se od četiri entiteta: Poruka, User, Event, Grupa.

## Opis tablica

### User
| Atribut         | Tip podatka          | Opis varijable            |
| :-------------  |:---------------------|:-----                     |
| User_UUID       | INT                  | Jedinstveni identifikator |
| User_Name       | varchar              | korisničko ime            |
| User_role       | varchar              | uloga (obični korisnik/predsjednik/administrator) |

### Grupa
| Atribut         | Tip podatka          | Opis varijable            |
| :-------------  |:---------------------|:-----                     |
| ID_Grupa        | INT                  | Jedinstveni identifikator |
| Naziv_Grupa     | varchar              | jedinstveno ime grupe     |

### Event
| Atribut         | Tip podatka          | Opis varijable              |
| :-------------  |:---------------------|:-----                       |
| ID_Event        | INT                  | Jedinstveni identifikator   |
| Event_Naziv     | varchar              | naziv aktivnosti            |
| Event_Datum     | date                 | darum održavanja aktivnosti |

### Poruka
| Atribut         | Tip podatka          | Opis varijable              |
| :-------------  |:---------------------|:-----                       |
| ID_Event        | INT                  | Jedinstveni identifikator   |
| message         | varchar              | tekst poruke u chatu        |
| UID_Pošiljatelj | INT                  | ID korisnika koji je poslao poruku |
| TIME_STAMP      | TIMESTAMP            | datum i vrijeme slanja poruke |

**napomena**: ključ relacije čini skup atributa {UID_Pošiljatelj, TIME_STAMP} jer se pretpostavlja da jedan korisnik ne može poslati više poruka u istom trenutku

## Dijagram baze podataka
ER dijagram baze podataka
![image (2)](https://github.com/user-attachments/assets/da36f207-188a-4996-b0e0-a434e1bc8e8b)
![image (3)](https://github.com/user-attachments/assets/57f43ea9-f488-4d31-a198-13c72cd6fca8)



