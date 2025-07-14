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
* **xap.xml** – XML verzija definicije procesne slike, koja omogućava drugim alatima ili aplikacijama da analiziraju kako su podaci mapirani unutar mreže. Koristi se za vizuelizaciju, dijagnostiku i automatsku obradu. 

Ovi fajlovi omogućavaju aplikaciji da ispravno komunicira sa uređajima u POWERLINK mreži prema unaprijed definisanoj konfiguraciji.

Kako je specifikacijama projektnog zadatka bilo zadano da se vrši jednobitni prenos, kroz openCONFIGURATOR je pokušano mapirati BOOL tip podatka za prenos kroz mrežu. Međutim, BOOL podatak je zapravo tipa UINT8, s tim da se koristi samo posljednji bit. Dakle, bez obzira na izmjene u .xdd fajlovima, prenos se i dalje zapravo vrši u obliku osmobitnih podataka. Ukoliko se pokuša eksplicitno izmijeniti veličina podataka koji se prenose, sam konfigurator će prijaviti greške pri blidanju datoteka.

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

U `main.c` se na sličan način kao i za MN korisniku nude opcije za upravljanje mrežom, s tim da su te opcije sada zapravo - postavi ulaze, uvećaj ulaze, smanji ulaze, ispiši ulaze ili izlaze. 

***

### Analiza hardverskog dijela

Mreža se sastoji iz tri Raspberry Pi uređaja, mrežnih (Ethernet) kablova, hub-a, 330Ω i 10kΩ otpornika, jednog dugmeta i jedne LED, te napajanja. Po potrebi se mogu povezati npr. tastatura, te ekran na Raspberry Pi uređaj kako bi se mogla vršiti interakcija sa mrežom (npr. kroz aplikaciju MN).

Dugme je povezano u pull-down konfiguraciji, odnosno, na izlazu se definiše logička nula kada dugme nije pritisnuto, a logička jedinica kada jeste. 
LED je povezana sa otpornikom da bi se ograničila struja koja će proteći kroz nju, odnosno, da bi se zaštitila od oštećenja. 

Raspberry Pi uređaji su preko mrežnih kablova i hub-a povezani u jednu mrežu. 

![network](https://github.com/sdejana/openPOWERLINK_app/blob/main/imgs/network.png)

_Izgled mreže_
 
***

### Integracija sistema i testiranje

Integracija sistema podrazumijeva povezivanje svih komponenata u funkcionalnu cjelinu – kako hardverski, tako i softverski. Hardverska integracija uključuje povezivanje Managing Node-a (MN) i Controlled Node-a (CN) u zajedničku Ethernet mrežu, kao i ispravno spajanje ulazno/izlaznih uređaja (dugmeta i LE diode) na GPIO pinove odgovarajućih Raspberry Pi uređaja.

Softverska integracija obuhvata:

* konfiguraciju POWERLINK mreže korištenjem openCONFIGURATOR-a ili korištenjem podrazumijevane konfiguracije,

* pokretanje MN i CN aplikacija na odgovarajućim Raspberry Pi uređajima.

Nakon povezivanja i pokretanja aplikacija, izvršeno je funkcionalno testiranje sistema. Dugme povezano na CN1 se koristi za slanje ulaznog signala MN-u. Kada MN primi signal, kao odgovor upravlja LE diodom na CN110 (uključuje je ili isključuje) i ta promjena se može direktno posmatrati.

Prilikom testiranja uočen je ispravan rad mreže i prenos signala, što potvrđuje uspješnu integraciju. Međutim, primjećuje se relativno spora reakcija sistema. Postoji nekoliko razloga za to:

* Korištenje wiringPi biblioteke za upravljanje GPIO pinovima, koja nije optimalna za real-time aplikacije jer koristi sporiji pristup preko sysfs interfejsa.

* Ciklus komunikacije u openPOWERLINK mreži koji zavisi od konfigurisanog perioda razmjene podataka između čvorova.

* Overhead u mrežnoj komunikaciji, naročito ako se koristi virtuelna mašina za MN.

### Rezultati
Uprkos navedenim kašnjenjima, sistem je funkcionalan i uspješno demonstrira funkcionalnosti koje su tražene tekstom zadatka. Kako nije zadano kašnjenje koje je dozvoljeno, nije moguće izvesti zaključak da li sistem ima pravovremenu reakciju.
