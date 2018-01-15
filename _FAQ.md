## Nemam Burst, kako da se priključim pool-u?
Ako posedujete nov nalog, možete upotrebiti naš "faucet" kako bi dobili 1 Burst. Pogledajte: [Kako se priključiti pool-u](https://github.com/BurstRO/pool.burstcoin.ro/wiki/_Pridru%C5%BEuvanje-pool-u)

## Već sam upotrebio 1 Burst da podesim ime. Šta sada da radim?
Naš "faucet" radi samo sa novim nalogom. Ako ste več uradili transakciju nećet moći da dobijete Burst na ovaj način. Postoje dve opcije: Možete zamoliti za pomoć na našem kanalu [Discord](https://discord.gg/aKbdwJ9) (Mnogi su dobili pomoć na ovaj način) ili potražiti drugi "faucet" koji nema ograničenje za nov nalog.

## Koliko mogu da zaradim sa xxx TB?
Na rudarenje Bursta dosta utiče faktor sreće a sa povečanjem kapaciteta direktno utičete i na ukupan iznso zarade.
Dobru projekciju zarade na mesečnom nivou možete pogledati na našem [Kalkulatoru](http://explore.burstcoin.ro/calculators). Vrednost "Base Target" se automatski popunjava na osnovu poslednjeg bloka, i može se videti i u samom programu za rudarenje.

![https://i.imgur.com/vJnxlsb.png](https://i.imgur.com/vJnxlsb.png)

kao i na stranici pool-a [http://pool.burstcoin.ro/](http://pool.burstcoin.ro/)

![https://i.imgur.com/6zEAxRj.png](https://i.imgur.com/6zEAxRj.png)

## Šta znače brojevi kao što su akcije (Shares) ili P.Burst u sekciji "Historical share"
![https://i.imgur.com/hvJK3dz.png](https://i.imgur.com/hvJK3dz.png)
* Best Deadline (najbolji rok) = Najbolji (najkrači) rok od kada smo rešili poslednji blok.
* Total Shares (ukupni broj akcija) = Broj akcija koje su se akumulirale od kada smo rešili poslednji blok.
* Rounds (Runde) = Broj blokova koji su prošli od kada smo rešili poslednji blok.
* P.Burst = Pending Burst. Količina Burst-a zarađena od poslednje isplate.

## P.Burst se nije promenio duži vremenski period. Da li nešto nije u redu?
Ovo uglavnom zavisi od kapaciteta sa kojim rudarite. Ako imate relativno mali kapacitet, recimo ispod 10TB, Vaša zarada će biti relativno mala u porđenju sa većim rudarima. Takođe potrebno je da razumete kako se Burst raspoređuje kada pool reši blok.
Pogledajte: [Kako se deli nagrada](https://github.com/BurstRO/pool.burstcoin.ro/wiki/_Kako-se-nagrada-deli)


## P.Burst je [---] ! Šta to znači?
Ovo označava da još niste zaradili Burst. Nastavite da kopatem, promeniće se!

## Dobijam grešku "Fast block or corrupted file". Da li trebam da uradim ponovo svoje plotove.
Ovaj tip greške:

![https://i.imgur.com/i2f6w5O.png](https://i.imgur.com/i2f6w5O.png)

Često je povezan sa  "Brzim blokom (Fast Block)", ili preciznije, Prijavili ste vaš najbolji rok u trenutku kada se pojavi onovi blok, samim tim vaš rok od prethodnog nloka se ne podudara sa rokom za novi blok. Ako se ovo dešava retko, najverovatnije da je sve u redu sa diskovima.

## Ovaj pool je u 80-20 režimu. Zar ovo ne ide na štetu malih rudara?
U prošlosti, mnogo rudara je pitalo, "Rešio sam blok, zašto nisam dobio ništa osim par Bursta na čekanju?". Ovo je bilo pitanje koje se ponavljalo skoro svakih 10 blokova sa 50-50 raspodelom.

Urađeno je istraživanje kako bi se utvrdio najbolji odnos a cilj je bio da se rudar koji reši blok odmah isplati.

Prvo smo probali 60-40, i samo su veliki rudari odmah bili isplaćivani.

Zatim smo probali 70-30 gde su i srednji rudari počeli da dobijaju ponešto od isplata.

Ali se najbolje pokazao odnos 80-20, gde su i mali rudari (10-30TB) bili odmah isplaćivani po rešavanju bloka.

Takođe je testiran i 90-10 sistem ali sa jako lošim rezultatima.

Na kraju je odlučeno da se ostane na 80-20 koji je dobar za sve, i pomaže da pool ostane na drugom mestu u svetu, sa najboljom isplatom za sve rudare u odnosu na ostale pool-ove.

## Dobijam grešku "the passphrase doesn't match reward recipient" u mom programu za rudarenje. Šta nije uredu?

![https://i.imgur.com/xpAdv5l.png](https://i.imgur.com/xpAdv5l.png)

Ovo se obično dešava kada ste se tek prijavili ili prebacili na novi pool i vaša prijava još nije verifikovana u blockchain-u. Potrebno je samo malo strpljenja kako bi se Vaša transakcija verifikovala (10-15 minuta odnosno 4 bloka).
