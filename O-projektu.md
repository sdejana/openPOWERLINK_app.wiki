## Analiza zahtjeva 

Specifikacije projektnog zadatka odnose se na specifičan prenos podataka i implementaciju sljedećih funkcionalnosti:
* Konfigurisanje POWERLINK mreže koju čine tri Raspberry Pi uređaja, od kojih su dva CN (_Controlled Node_) čvora i jedan je MN (_Managing Node_).
* Jednobitni prenos kroz mrežu.
* Uvezivanje dugmeta i LED tako da se dugmetom koje je povezano na jedan uređaj kontroliše LED na drugom uređaju (pritisnuto dugme uključuje diodu).

***

## Faze implementacije 
### Podešavanje konfiguratora 
Svaka POWERLINK mreža opisana je pomoću konfiguracionih fajlova koji definišu topologiju mreže, komunikacione parametre i mapiranje podataka. U tu svrhu koristi se alat *openCONFIGURATOR*, koji omogućava jednostavno vizuelno konfigurisanje MN i CN uređaja u mreži.
openCONFIGURATOR koristi sledeće fajlove:
* **XDD (XML Device Description)** – opisuje funkcionalne mogućnosti uređaja, uključujući podržane komunikacione objekte i parametre. Ovaj fajl se koristi kao osnov za dodavanje uređaja u mrežu.
* **XDC (XML Device Configuration)** – predstavlja konkretnu konfiguraciju uređaja u okviru određene mreže. Na osnovu XDD fajla, korisnik podešava vrijednosti parametara i čuva ih u XDC fajlu. 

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
#### Aplikacija za Managing Node (demo_mn_console)

Ova aplikacija predstavlja demonstraciju upravljačke aplikacije (MN) u POWERLINK mreži sa efektom "trčećeg svjetla" (running light). Aplikacija šalje 8-bitne digitalne izlaze prema CN čvorovima, pri čemu se brzina efekta kontroliše na osnovu digitalnih ulaza koje prima sa CN-ova. \
Struktura aplikacije: 
* Na početku se definiše broj LED bitova, maksimalan broj čvorova, i početna brzina animacije.
```c
#define DEFAULT_MAX_CYCLE_COUNT 20
#define APP_LED_COUNT_1         8
#define APP_LED_MASK_1          (1 << (APP_LED_COUNT_1 - 1))
#define MAX_NODES               255
```
* Potom se definiše struktura kojom se prati stanje svih CN čvorova.
```c
typedef struct
{
    UINT leds;
    UINT ledsOld;
    UINT input;
    UINT inputOld;
    UINT period;
    int  toggle;
} APP_NODE_VAR_T;
```
* Svaki CN dobija svoj ```APP_NODE_VAR_T```, a svi parametri se inicijalizuju na nulu. Poziva se funkcija ```initProcessImage()``` da bi se rezervisala i povezala memorija za procesnu sliku (input/output).
```c
int aUsedNodeIds_l[] = {1, 32, 110, 0};  // ID-evi CN-ova koji se koriste
APP_NODE_VAR_T aNodeVar_l[MAX_NODES];   // Svaki CN ima svoje stanje
```
* Glavni dio programa - funkcija ```processSync() ```
1. Čekanje i razmjena sa čvorovima
```c
oplk_waitSyncEvent(100000);
oplk_exchangeProcessImageOut();
```
2. Čitanje digitalnih ulaza
```c
aNodeVar_l[0].input = pProcessImageOut_l->CN1_DigitalInput_00h_AU8_DigitalInput;
```
Ulazi se čitaju iz procesne slike (npr. CN1 šalje stanje dugmeta). 

3. Generisanje "trčećeg svjetla"
```c
aNodeVar_l[i].period = (aNodeVar_l[i].input == 0) ? 1 : (aNodeVar_l[i].input * 20);
```
Ulaz određuje brzinu efekta trčećeg svjetla. Ako je 0, promjena stanja LE dioda se brzo izvršava, inače je proporcionalno usporena.
```c
if (cnt_l % aNodeVar_l[i].period == 0)
{
    if (aNodeVar_l[i].leds == 0x00)
    {
        aNodeVar_l[i].leds = 0x1;
        aNodeVar_l[i].toggle = 1;
    }
    else
    {
        if (aNodeVar_l[i].toggle)
        {
            aNodeVar_l[i].leds <<= 1;
            if (aNodeVar_l[i].leds == APP_LED_MASK_1)
                aNodeVar_l[i].toggle = 0;
        }
        else
        {
            aNodeVar_l[i].leds >>= 1;
            if (aNodeVar_l[i].leds == 0x01)
                aNodeVar_l[i].toggle = 1;
        }
    }
}
```
LED se pomjera lijevo ili desno u zavisnosti od toggle stanja. 

4. Slanje izlaza nazad ka CN čvorovima
```c
pProcessImageIn_l->CN1_DigitalOutput_00h_AU8_DigitalOutput = aNodeVar_l[0].leds;
```
Ova linija postavlja izlaz ka CN1 — tj. LED stanje koje treba prikazati na tom čvoru.

U ```main.c``` datoteci implementirana je **glavna funkcija** i tok rada za konzolnu MN (Managing Node) aplikaciju u openPOWERLINK mreži. \
Glavni dijelovi su funkcije: 
- `main()` – Ulazna tačka programa (omogućava korisniku da resetuje čvor, izađe iz aplikacije i slično)
- `initPowerlink()` – Inicijalizacija openPOWERLINK steka
- `loopMain()` – Glavna petlja aplikacije (u kojoj se izvršava sama logika upravljanja)
- `shutdownPowerlink()` – Isključuje POWERLINK komunikaciju
- `getOptions()` – Parsira komandne argumente

***

#### Aplikacija za Controlled Node (demo_cn_console)

Ova aplikacija predstavlja demonstraciju konfiguracije **Controlled Node-a (CN)** u POWERLINK mreži. Simulira jednostavan ulazno-izlazni uređaj koji koristi jedan bajt digitalnog ulaza i izlaza.
CN učestvuje u PDO razmjeni podataka sa MN (Managing Node), pri čemu: 
* prima 8-bitne izlazne podatke (npr. stanje LED dioda) 
* šalje 8-bitne ulazne podatke (npr. stanje dugmadi).

**Struktura aplikacije:** 

1. Na početku se definišu ulazna i izlazna procesna slika:
```c
typedef struct {
   UINT8 digitalIn;
} PI_IN;

typedef struct {
   UINT8 digitalOut;
} PI_OUT;
```
Ulaz (`digitalIn`) i izlaz (`digitalOut`) predstavljaju po 1 bajt (8 bitova).

2. Potom se vrši inicijalizacija aplikacije: `initApp()`
```c
ret = oplk_allocProcessImage(sizeof(PI_IN), sizeof(PI_OUT)); // rezervisanje prostora sa procesnu sliku
```
Potrebno je povezati polja `PI_IN` i `PI_OUT` sa odgovarajućim objektima u rječniku podataka (Object dictionary). 
```c
ret = oplk_linkProcessImageObject(0x6000, 0x01, offsetof(PI_IN, digitalIn), FALSE, obdSize, &varEntries); 
ret = oplk_linkProcessImageObject(0x6200, 0x01, offsetof(PI_OUT, digitalOut), TRUE, obdSize, &varEntries);
```

Glavni dio aplikacije je funkcija `processSync()`. Ona se sastoji iz nekoliko koraka.
* Čeka se dolazak Sync eventa:
```c 
oplk_waitSyncEvent(100000); 
```
* Ažurira se izlazna procesna slika (čita šta je MN poslao CN-u):
```c 
ret = oplk_exchangeProcessImageOut();
```
```c
digitalOut_l = pProcessImageOut_l->digitalOut;
```
* Potom se piše u ulaznu procesnu sliku (šalje šta CN trenutno vidi MN-u):
```c
pProcessImageIn_l->digitalIn = digitalIn_l;
ret = oplk_exchangeProcessImageIn();
```

Ostale funkcije koje se koriste odnose se na upravljanje ulazima i prikaz izlaza:
* `setupInputs()` – postavlja početno stanje digitalnih ulaza na 00000001 (prva LED uključena).
* `increaseInputs()` – pomjera aktivni bit ulaza ulijevo (<<), ali tako da se nakon pomjeranja osmog bita vraća na prvi bit.
* `decreaseInputs()` – pomjera aktivni bit udesno (>>).
* `printInputs() / printOutputs()` – ispisuju trenutno stanje ulaza i izlaza u obliku *-*-*-*- (* <=> ,,1", - <=> ,,0").


### Analiza hardverskog dijela
### Integracija sistema i testiranje
### Rezultati