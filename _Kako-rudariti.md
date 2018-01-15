**Ovaj vodič podrazumeva da plotovanje i rudarenje obavljat preko Windows operativnog sistema**

# Pregled
Rudarenje Burst kripto valute se sastoji iz dva dela:
1. Plotovanje - prirpemanje hard diskova za rudarenje
2. Rudarenje

**Plotovanje (Plotting)** je proces pravljenja plot fajlova koji se sasotje od prethodno izračunatih rešenje za blok i sa potvrdom **rokova (deadlines)**

**Rudarenje (Mining)** je proces prijema informacija o bloku iz blokchaina a zatim skeniranje svih raspoloživih plot fajlova kako bi se našlo rešenje. Svako rešenje ima svoj rok a blok dobija rudar koji ponudi rešenje sa najkraćim rokom. 
 
# Plotovanje - Plotting
## Numerički ID naloga
Kako bi plotove povezali sa vašim nalogom, potrebno je da obezbedite numeričku Burst adresu. (Ovo je prost prikaz Vašeg naloga u numeričkom obliku). Numerički ID se može dobiti levim klikom na Vaš Burst ID u novčaniku a zatim izaberete opciju "Copy Numeric Account ID". Numerički ID će zatim biti kopiran u clipboard.

Takođe moćete posetiti [http://explore.burstcoin.ro/](http://explore.burstcoin.ro/) i uraditi pretragu vaše adrese u obliku BURST-XXXX-XXXX-XXXX-XXXXX, ili otići direktno http://explore.burstcoin.ro/address/BURST-XXXX-XXXX-XXXX-XXXXX

## Nonces
Svaki plot fajl se sastoji od mnogo delova koji se nazivaju "Nonce". Svaki "Nonce" je veličine 262144. Množeći ovu veličinu sa brojem "nonce" u jednom plot fajlu dobija se veličina plot fajla ili ako već znate koju veličinu plot fajla želite, možete veličinu fajla podeliti sa 262144 i dobiti broj "nonce". Pitanje šta je tačno "Nonce" prelazi okvire ovog kratkog upustva ali za više informacija možete posetiti sledeći link [Tehnička dokumentacija](https://github.com/BurstRO/pool.burstcoin.ro/wiki/Technical-and-Reference-Documents_srb).
Međutim jako je bitno znati da dva različita vajla ne smeju da imaju isti "nonce" u sebi.

## Upotreba XPlotter-a
[https://github.com/Blagodarenko/XPlotter](https://github.com/Blagodarenko/XPlotter)

XPlotter je program koji radi iz comandnog prozora (cmd) koji generiše maksimalno optimizovane plotove (povećana efikasnost čitanja). Za razliku od GPU rudarenja, Xplotter koristi procesor kako bi izračunao rešenja koja se zatim zapisuju u plot fajl.

> Iz razloga što se kriptografski rešenja računaju pomoću Vašeg jedinstvenog numeričkog IDa, ta rešenja su jedinstvena za Vaš nalog.

Za opštu upotrebu pogledajte README.md na prethodno pomenutom linku. Obratite posebnu pažnju na skeciju "Threads", koja takođe sadrži invormacije o različitim procesorskim instrukcijama (SSE, AVX, AVX2 etc) i koje se mogu koristiti sa odgovarajućim Xplotter programom. (XPlotter.exe, XPlotter_avx, XPlotter_avx2). AVX2 je generalno brži od AVX a AVX od SSE.

### Plot fajlovi bez preklapanja
Kao što smo već pomenuli ranije, posedovanje istog "nonces" dela u više fajlova je ekstremno gubljenje resursa, ali se ono može izbeći izborom adekvatnog početnog broja za "nonces" (**staring nonces**, -sn opcija) i broja "nonces"-a po fajlu (**number of nonces**, -n opcija) prilikom pokretanja Xplotter-a.

**Primer: kontinulani plot fajlovi**

Pretpostavimo da ste želeli da kreirate određeni broj fajlova veličine 500GB. U ovom slučaju možete koristiti Xplotter kao što je prikazano noiže
```
Plot file #1: XPlotter_avx 16534876576354187354 -sn 0 -n 2000000 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 2000000 -n 2000000 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 4000000 -n 2000000 -t 8 -p D:\plots
etc.
```

``Ovde možete primetiti da nije potrebno dodavati broj 1 sledećoj početnoj "nonces" vrednosti. Ovo je zatp što 2000000 "nonces"-a počinje od 0 tako da idu od 0 do 1999999 tako da početna vrednost "nonces" za sledeći fajlo može da počne od 2000000.``

Ovim se sprečava bilo kakvo preklapanje između plot fajlova.

**Primer: razdvojeni plot fajlovi**

Ovaj primer ilustruje jednu od mogućih strategija za lakšu manipulaciju plot fajlova ali ne sa toliko regularnom veličinom. Ovaj način koristi činjenicu da su praznine između plot fajlova prihvatljive.
Pretpostavimo da posedujete 500GB hard disk. Kao što svi znamo nije moguće stvarno iskoristiti 500GB prostora na njima zbog načina na koji se kapacitet računa. Ono što možemo da uradimo je da izbacimo opciju -n iz komandne linije, što dozvoljava Xplotter-u da iskoristi sav raspoloživ prostor na disku (što je manje od 2000000 i bliže je vrednosti od 1773834). *Možemo* podesiti -sn da bude kontinualan ali ako prosto dodamo 2000000 kao inkrementalnu vrednost, postaje mnogo lakše za organizaciju plot fajlova:

```
Plot file #1: XPlotter_avx 16534876576354187354 -sn 0 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 2000000 -t 8 -p E:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 4000000 -t 8 -p F:\plots
etc.
```

# Rudarenj
Sada kada imamo plot fajlove, možemo početi sa rudarenjem!

## Korišćenje Blago Miner programa za rudarenje
[https://github.com/Blagodarenko/miner-burst](https://github.com/Blagodarenko/miner-burst)

### Podešavanje programa da rudari u pool-u
I pored toga što smo na naš nalog podesili da rudari u pool-u, moramo se postarati i da sam program šalje svoje rokove (deadlines) na pravo mesto kao i da može da nađe naše plot fajlove.

Ovde možete videti primer kako **miner.conf** fajl treba da izgleda:
```
{
   "Mode" : "pool",
   "Server" : "pool.burstcoin.ro",
   "Port": 8080,

   "UpdaterAddr" : "pool.burstcoin.ro",
   "UpdaterPort": "8080",

   "InfoAddr" : "pool.burstcoin.ro",
   "InfoPort": "8080",

   "EnableProxy": false,
   "ProxyPort": 8126,

   "Paths":["P:\\plots","D:\\plots","F:\\plots"],
   "CacheSize" : 10000,

   "Debug": true,
   "UseHDDWakeUp": true,

   "TargetDeadline": 7889231,

   "SendInterval": 100,
   "UpdateInterval": 950,

   "UseLog" : true,
   "ShowWinner" : true,
   "UseBoost" : true,

   "WinSizeX": 76,
   "WinSizeY": 60
}
```
Obratite pažnju na opcije "hostnames" (pool.burstcoin.ro)i port (8080), takođe obratite pažnju da Windows putanje do Vaših plot fajlova moraju da budu sa duplim \\ (\ je izlazni karakter).

Kada je sve ovo podešeno, moćete pokrenuti program.

Ttebalo bi da vidite adresu pool-a u svetlo plavoj boji, kao i spisak direktorijuma sa Vašim plot fajovima:
![https://i.imgur.com/MJlUAeD.png](https://i.imgur.com/MJlUAeD.png)

Kada program za rudarenje nađe blok, i počne sa rudarenjem, to bi trebalo da izgleda slično primeru ispod:
![https://i.imgur.com/APhzvFT.png](https://i.imgur.com/APhzvFT.png)

Tamno zelena označava da je program našao rok.
Plava označava da je rok poslat pool-u.
Svetlo zeleno označava da je rok prihvaćen od strane pool-a.

Ako vidite sve ove stvari, uspešno ste podesili program Blago Miner!

# Koriščenje programa CreepMiner za rudarenje
[https://github.com/Creepsky/creepMiner](https://github.com/Creepsky/creepMiner)

### Configuring the miner to mine for the pool
I pored toga što smo na naš nalog podesili da rudari u pool-u, moramo se postarati i da sam program šalje svoje rokove (deadlines) na pravo mesto kao i da može da nađe naše plot fajlove.

Ovde možete videti primer kako **miner.conf** fajl treba da izgleda:
```
{
    "logging" : {
        "config" : "information",
        "general" : "information",
        "logfile" : false,
        "miner" : "information",
        "nonceSubmitter" : "information",
        "output" : {
            "dirDone" : true,
            "lastWinner" : true,
            "nonceConfirmed" : true,
            "nonceFound" : true,
            "nonceFoundTooHigh" : false,
            "nonceSent" : true,
            "plotDone" : false
        },
        "outputType" : "terminal",
        "path" : "",
        "plotReader" : "information",
        "plotVerifier" : "information",
        "progressBar" : {
            "fancy" : true,
            "steady" : true
        },
        "server" : "fatal",
        "session" : "error",
        "socket" : "off",
        "useColors" : true,
        "wallet" : "fatal"
    },
    "mining" : {
        "benchmark" : {
            "active" : false,
            "interval" : 60
        },
        "bufferChunkCount" : 8,
        "cpuInstructionSet" : "SSE2",
        "getMiningInfoInterval" : 3,
        "gpuDevice" : 0,
        "gpuPlatform" : 0,
        "intensity" : 1,
        "maxBufferSizeMB" : 0,
        "maxPlotReaders" : 0,
        "passphrase" : {
            "algorithm" : "aes-256-cbc",
            "decrypted" : "",
            "deleteKey" : false,
            "encrypted" : "",
            "iterations" : 1000,
            "key" : "",
            "salt" : ""
        },
        "plots" : [
            "D:\\plots",
            "P:\\plots",
            "F:\\plots"
        ],
        "processorType" : "CPU",
        "rescanEveryBlock" : true,
        "submissionMaxRetry" : 300,
        "targetDeadline" : "3m 0d 00:00:00",
        "timeout" : 3,
        "urls" : {
            "miningInfo" : "http://pool.burstcoin.ro:8080",
            "submission" : "http://pool.burstcoin.ro:8080",
            "wallet" : "https://wallet.burstcoin.ro"
        },
        "useInsecurePlotfiles" : false,
        "wakeUpTime" : 60,
        "walletRequestRetryWaitTime" : 3,
        "walletRequestTries" : 5
    },
    "webserver" : {
        "activeConnections" : 8,
        "calculateEveryDeadline" : false,
        "connectionQueue" : 64,
        "credentials" : {
            "pass" : "",
            "user" : ""
        },
        "cumulatePlotsizes" : true,
        "forwardMinerNames" : true,
        "forwardUrls" : [

        ],
        "start" : true,
        "url" : "http://localhost:8080"
    }
}
```
Ovde obratite posebnu pažnju da adrese budu ispravno podešene. (**http://pool.burstcoin.ro:8080**) za **miningInfo** i **submission**, takođe obratite pažnju da Windows putanje do Vaših plot fajlova moraju da budu sa duplim \\ (\ je izlazni karakter).

Kada je sve ovo podešeno, moćete pokrenuti program.

Treba proveriti da su adrese za **miningInfo** i **submission** dobro podešene, i da je program pronašao sve vaše plot fajlove.

![https://i.imgur.com/wkKl1O5.png](https://i.imgur.com/wkKl1O5.png)

Kada program za rudarenje nađe blok, i počne sa rudarenjem, to bi trebalo da izgleda slično primeru ispod:
![https://i.imgur.com/QfXipTn.png](https://i.imgur.com/QfXipTn.png)

Siva označava da je program našao rok.
Tamno zelena označava da je rok poslat pool-u.
Svetlo zeleno označava da je rok prihvaćen od strane pool-a.

Ako vidite sve ove stvari, uspešno ste podesili program Blago Miner!