# Isplate
* Isplata je četiri puta dnevno, posle prvog rešenog bloka u 7AM, 11AM, 5PM i 11PM GMT+2 (Rumunija), minimum 50 Burst-a.
* Momentalna isplata za 150 i više Burst-a.
* Taksa Pool-a je 2%
* Taksa po transakciji je 0.5% (ili minimum 1 burst definisano mrežom)
* Podela rešenog bloka je 50-50 (50% na akcije u trenutnoj rundi, 50% na istorijske akcije) (pogledajte: [kako se deli nagrada](https://github.com/BurstRO/pool.burstcoin.ro/wiki/How-reward-is-split_srb))

# Akcije (Shares)
Vrednost kranjeg roka kog je rudar poslao se konvertuje u vrednost akcija koristeći sledeću jednačinu:
Deadline value from the miner is converted into share values using this equation:

``share = 1000 / ( NetDiff * Deadline + 1 ) * 0.75``

Gde se NetDiff (Težina kopanja - network difficulty) računa pomoću:

``Block0-BaseTarget / Block#N-BaseTarget``

# Maksimalan rok koji rudar može da prijavi
Gornji limit za rok je 3 meseca ( 7889231 ), ova vrednost bi trebalo da je dovoljna za sve rudare.
Dodatak: Kako bi se sprečilo nepotrebno korišćenje serverskih resursa, ako posedujete veči kapacitet od 30TB molimo Vas da podesite limit za maksimalni rok na 30 dana. Lošiji rok poslat posle već poslatog boljeg roka neće Vam doneti više zarade, tako da pomozite Vi nama kako bi mi pomogli Vama!
