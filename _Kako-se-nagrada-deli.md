# Osnove
Kada pool reši blok, nagrada u Burst-ima se deli u odnosu na trenutnu distribuciju akcija. Ako pool ne reši blok, akcije dodeljene na osnovu najboljeg prijavljenog roka prelaze u istorijske akcije.  

# Opširnije
Rudari u poolu dobijaju Burst kada pool reši blok.
Nagrada za rešeni blok se deli na **50%/50%** između trenutnih i istorijskih akcija.

**Trenutne** akcije se računaju na osnovu najboljeg roka koji je rudar prijavio pool-u za **trenutni** blok.

**Istorijske** akcije se raćunaju na isti način stim što pool čuva podatke za sve istorijske blokove.

Ako pool ne reši blok, trenutne akcije se resetuju na 0 za novi blok.
Istorijske akcije se čuvaju i uključuju novi rok za svakog rudara.

Ako pool reši blok, rudari dobijaju nagradu u skladu sa njihovim trenutnim akcijama + istorijskim akcijama.

# Primer
Ovde možete videti mali isečak iz log fajla koji prikazuje distribuciju Burst-a
Ovaj blok je imao vrednost nagrade **1220* i taksi **43** Burst-a

```
Payment Block#451423 allocated fund = 631.5
Payment Block#451422 allocated fund = 315.75
Payment Block#451421 allocated fund = 157.87
Payment Block#451420 allocated fund = 78.93
Payment Block#451419 allocated fund = 39.46
Payment Block#451418 allocated fund = 19.73
Payment Block#451417 allocated fund = 9.86
Payment Block#451416 allocated fund = 4.93
Payment Block#451415 allocated fund = 2.46
Payment Block#451414 allocated fund = 1.23
Payment Block#451413 allocated fund = 0.61
```

Tako da za rešeni blok, količina Bursta koja će biti dodeljena rudarima koji su prijavili svoj rok je **1263*50% = 631.5**
Ovih 631.5 Burst-a se raspoređuju proporcijalno roku koji su rudari prijavili. Bolji rok više Burst-a.

Ostalih **631.5** Bursta- (1263-631.5) se raspoređuje na sličan način. Distribucija je proporcijalna roku rudara koji je sačuvan za istorijske blokove. **To su istorijske akcije**. podela 50-50 se nastavlja za svaki istorijski blok, dok se sav preostali Burst ne raspodeli.
* 631.5*50%=**315.75** -> Podeljeno na osnovu akcija, ostavljajući za sledeći blok 315.75 Burst-a
* 315.75*50%=**157.875** -> Podeljeno na osnovu akcija, ostavljajući za sledeći blok 157.875 Burst-a
* 157.875*50%=**78.9375** .... i tako dalje dok se sav burst ne raspodeli.

U relanosti, posle 10 istorijskih blokova, raspodela je jako mala i može se zanemariti.