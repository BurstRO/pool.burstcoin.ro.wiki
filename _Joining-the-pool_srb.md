Ovaj vodič podrazumeva da:
1. Imate otvoren Burst nalog.
2. Želite da se priključite našem pool-u kako bi počeli rudarenje.

# Uvod
Kao i sve stvari vezane za Burst, pridruživanje pool-u zahteva transakciju a tu postoji minimalni iznos takse (obavezan od strane Burst mreže) od 1 Burst-a.

Za potpuno nov nalog, ovo može da bude problem zato što novi korisnik nema 1 Burst. Zato postoje mesta gde novi korisnik može dobiti 1 Burst i zovu se **"faucets"**. **"Faucets"** se baziraju na dobrovoljnim donacijama korisnika.


# Upotreba "fauceta"
**"Faucet" je namenjen isključivo novim korisnicima. Ako ste na Vašem nalogu imali bilo kakvu transakciju, neće Vam biti omogućeno da dobijete besplatan Burst.**

Naš "faucet" je zaštićen šifrom kako bi se sprečile zloupotrebe. Kako bi dobili kod, potrebno je da se pridužite našem [Discord](https://discord.gg/aKbdwJ9) serveru. (Svakako ćete želeti da se pridružite, pošto imamo odličnu zajednicu).

Kada pristupite nekom od naših kanala, na primer #general-en, otkucajte ``!faucet``.
Onda će Vam BOT, BurstROBot, dodeliti kod za "faucet"
Sledeći korak kako bi dobili prvi Burst je da odete na [http://explore.burstcoin.ro/faucet](http://explore.burstcoin.ro/faucet) i unesete Vašu Burst adresu (BURST-XXXX-XXXX-XXXX-XXXXX) i prethodno dobijeni kod, rešite "Capcha" i kliknite "SEND ME SOME BURST".

Sada je 1 Burst na putu ka Vašem nalogu!

...osim u slučaju da vidite ovo:

![Virgin](https://i.imgur.com/VDXEKJ1.png)

Ovo znači da na nalogu koji ste prijavili za besplatan burst nije nov, odnosno da su već registrovane neke transakcije i samim tim nije moguće dobiti 1 Burst. (Napomena: Promena imena je isto transakcija i košta 1 Burst)

# Pridruživanje pool-u
Sada kada imate bar jedan Burst na Vašem nalogu, imate mogućnost da se pridružite pool-u. Ovo se radi tako što odete na link: [https://wallet.burstcoin.ro/rewardassignment.html](https://wallet.burstcoin.ro/rewardassignment.html)


> Napomena: Ovo se može odraditi na bilo kom elektronsom novčaniku (wallet), pa čak i na lokalnom ako ga posedujete i ako je u funkciji. Na primer, [http://localhost:8080/rewardassignment.html](http://localhost:8080/rewardassignment.html) će isto raditi.

Sada je potrebno u polju "Reward recipient" staviti adresu pool-a (BURST-GG4B-34Y9-ZXGV-FNTNJ). Ovo polje je već popunjeno ako koristite naš online novčanik. Nakon toga je potrebno popuniti polje "Your secret passphrase:" sa šifrom kojom pristupate Vašem novčaniku i pritisnuti dugme "Submit".

Ovim postupkom Vi ustvari šaljete instrujciju blokchain-u da kada god Vi rešite blok, nagrada ide pool-u umesto direktno Vama. Potrebno je par minuta kako bi se Vaša transakcija u Blockchain-u potvrdila. (Tačnije 4 bloka).


U Vašem novčaniku bi sada trebalo da se vidi transakcija koja otprilike izgleda ovako:

![https://i.imgur.com/eO6zGcd.png](https://i.imgur.com/eO6zGcd.png)

Ali **Conf.** kolona će verovatno igledati "**/**" neko vreme. Nakon par blokova ovo "**/**" će se promeniti u broj i tada je sve podešeno.

## Dobrodošli u pool!