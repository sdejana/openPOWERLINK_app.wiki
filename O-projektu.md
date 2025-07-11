## Analiza zahtjeva 

Specifikacije projektnog zadatka odnose se na specifičan prenos podataka i implementaciju sljedećih funkcionalnosti:
* Konfigurisanje POWERLINK mreže koju čine tri Raspberry Pi uređaja, od kojih su dva CN (_Controlled Node_) čvora i jedan je MN (_Manager Node_).
* Jednobitni prenos kroz mrežu.
* Uvezivanje dugmeta i LED tako da se dugmetom koje je povezano na jedan uređaj kontroliše LED na drugom uređaju (pritisnuto dugme uključuje diodu).

***

## Faze implementacije 
### Podešavanje konfiguratora 
Svaka POWERLINK mreža opisana je pomoću konfiguracionih fajlova koji definišu topologiju mreže, komunikacione parametre i mapiranje podataka. U tu svrhu koristi se alat *openCONFIGURATOR*, koji omogućava jednostavno vizuelno konfigurisanje MN i CN uređaja u mreži.
openCONFIGURATOR koristi sledeće fajlove:
* **XDD (XML Device Description)** – opisuje funkcionalne mogućnosti uređaja, uključujući podržane komunikacione objekte i parametre. Ovaj fajl se koristi kao osnov za dodavanje uređaja u mrežu.
* **XDC (XML Device Configuration)** – predstavlja konkretnu konfiguraciju uređaja u okviru određene mreže. Na osnovu XDD fajla, korisnik podešava vrijednosti parametara i čuva ih u XDC fajlu. \

Na osnovu definisane konfiguracije, openCONFIGURATOR generiše izlazne fajlove poput mnobd.cdc, xap.h i xap.xml, koji se koriste u aplikaciji za inicijalizaciju i upravljanje POWERLINK mrežom:
* **mnobd.cdc** (Master Node Object Dictionary) – sadrži kompletnu konfiguraciju mreže, uključujući sve Controlled Node uređaje, njihove komunikacione parametre i mapiranja. Koristi se za inicijalizaciju i podešavanje Master Node-a u toku pokretanja mreže.
* **xap.h** – generisani C header fajl koji sadrži strukture koje opisuju procesnu sliku (process image). Može se direktno uključiti u izvorni kod aplikacije, omogućavajući programski pristup ulaznim i izlaznim podacima uređaja.
* **xap.xml** – XML verzija definicije procesne slike, koja omogućava drugim alatima ili aplikacijama da analiziraju kako su podaci mapirani unutar mreže. Koristi se za vizuelizaciju, dijagnostiku i automatsku obradu. \

Ovi fajlovi omogućavaju aplikaciji da ispravno komunicira sa uređajima u POWERLINK mreži prema unaprijed definisanoj konfiguraciji.

#### Podešavanje i pokretanje openConfiguratora kroz Eclipse C&C++ 2020 okruženje

Potrebno je preuzeti Eclipse C&C++ 2020 verziju zbog kompatibilnosti sa openConfigurator plug-in - om, a što se može učiniti klikom na [link](https://www.eclipse.org/downloads/packages/release/2020-03/r). Takođe, potrebno je voditi računa o korištenom operativnom sistemu i u skladu sa tim izabrati verziju za preuzimanje. \
Nakon preuzimanja, potrebno je raspakovati .zip datoteku u željeni direktorijum. Pošto Eclipse C&C++ 2020 koristi Java 8 verziju, nije potrebno ručno podešavati verziju Java JDK koji će se koristiti. 
Eclipse se pokreće dvoklikom na .exe datoteku koja se nalazi u raspakovanom direktorijumu. Nakon pokretanja aplikacije, otvara se prozor koji od korisnika zahtijeva da izabere radni direktorijum gdje će se čuvati projekti, postavke projekata i lokalne konfiguracije. \
![slika]() \
Nakon odabira radnog direktorijuma, otvara se početna strana samog programa. Sada je potrebno dodati plug-in za openPOWERLINK tipove projekta. \
![slika]()\
![slika]()\
Moguće je odabrati postojeću POWERLINK mrežu, te je uvesti kao projekat, a potom analizirati čvorove u mreži i konfiguraciju.
![slika]() \
U dostupnoj implementaciji jedne mreže sa tri čvora - dva CN i jednog MN koristi se osmobitni prenos podataka. Neke od osnovnih osobina su: 
- **Veličina procesne slike:**
  - Ulaz: `1 byte` po CN čvoru
  - Izlaz: `1 byte` po CN čvoru
- **PDO mapiranje (Object Dictionary)**

| Objekat (indeks)        | Podobjekat (podindeks) | Opis                      | Tip    |
|----------------|-----------|---------------------------|--------|
| `0x6000`       | `0x01`    | Digitalni ulaz   | `UINT8` |
| `0x6200`       | `0x01`    | Digitalni izlaz | `UINT8` |


***

### Analiza postojećeg koda
#### Aplikacija za Manager Node (demo_mn_console)
#### Aplikacija za Controlled Node (demo_cn_console)
### Analiza hardverskog dijela
### Integracija sistema i testiranje
### Rezultati