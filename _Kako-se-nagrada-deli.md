# Osnove
Kada pool reši blok, nagrada u Burst-ima se deli u odnosu na trenutnu distribuciju akcija. Ako pool ne reši blok, akcije dodeljene na osnovu najboljeg prijavljenog roka prelaze u istorijske akcije.  

# Opširnije
Rudari u poolu dobijaju Burst kada pool reši blok.
Nagrada za rešeni blok se deli na **80%/20%** između trenutnih i istorijskih akcija.

**Trenutne** akcije se računaju na osnovu najboljeg roka koji je rudar prijavio pool-u za **trenutni** blok.

**Istorijske** akcije se raćunaju na isti način stim što pool čuva podatke za sve istorijske blokove.

Ako pool ne reši blok, trenutne akcije se resetuju na 0 za novi blok.
Istorijske akcije se čuvaju i uključuju novi rok za svakog rudara.

Ako pool reši blok, rudari dobijaju nagradu u skladu sa njihovim trenutnim akcijama + istorijskim akcijama.

# Primer
Ovde možete videti mali isečak iz log fajla koji prikazuje distribuciju Burst-a
Ovaj blok je imao vrednost nagrade **1220* i taksi **5** Burst-a

```
14:35:02 Last Block: 444114 We Won - Won By: BURST-NA6S-8RZX-7H9J-36KPX
Payment Block#444114 allocated fund = 980.00
Payment Block#444113 allocated fund = 196.00
Payment Block#444112 allocated fund = 39.20
Payment Block#444111 allocated fund = 7.84
Payment Block#444110 allocated fund = 1.57
Payment Block#444109 allocated fund = 0.31
Payment Block#444108 allocated fund = 0.06
Payment Block#444107 allocated fund = 0.01
```

Tako da za rešeni blok, količina Bursta koja će biti dodeljena rudarima koji su prijavili svoj rok je **1225*80% = 980**
Ovih 980 Burst-a se raspoređuju proporcijalno roku koji su rudari prijavili. Bolji rok više Burst-a.

Ostalih **245** Bursta- (1225-980) se raspoređuje na sličan način. Distribucija je proporcijalna roku rudara koji je sačuvan za istorijske blokove. **To su istorijske akcije**. podela 80-20 se nastavlja za svaki istorijski blok, dok se sav preostali Burst ne raspodeli.
1. 245*80%=**196** -> Podeljeno na osnovu akcija, ostavljajući za sledeći blok 49 Burst-a(245-196)
2. 49*80%=**39.2** -> Podeljeno na osnovu akcija, ostavljajući za sledeći blok 9,8 Burst-a (49-39.2)
2. 9.8*80%=**7.84** .... i tako dalje dok se sav burst ne raspodeli.

U relanosti, posle 5 istorijskih blokova, raspodela je jako mala i može se zanemariti.