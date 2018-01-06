# Payments
* Payout four times per day, on first block hit after 7AM 11AM 5PM 11PM Romania time, minimum 50 Burst.
* Instant payout over 150 Burst.
* Pool fee is 2%
* Transaction fee is 0.5% (or minimum 1 burst as required by the network)
* Block split ratio 80-20 (80% current round, 20% history) (see: [How reward is split](https://github.com/BurstRO/pool.burstcoin.ro/wiki/How-reward-is-split))

# Shares
Deadline value from the miner is converted into share values using this equation:

``share = 1000 / ( NetDiff * Deadline + 1 ) 0.75``

where NetDiff (network difficulty) is calculated by:

``Block0-BaseTarget / Block#N-BaseTarget``

# Deadline limit
3 month Deadline limit ( 7889231 ), that should be ok for every miner.
Note: To prevent wasting server resources, if you have a big miner (30TB+) please setup a small deadline ( 30 days ). Worse deadlines submitted than the best one already sent will not give you more money/shares. So please help me to help you !!!