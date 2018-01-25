## I have no Burst, how can I join the pool?
If you have a brand new account, you will be able to use our faucet to get 1 free Burst. See: [Joining the pool](https://github.com/BurstRO/pool.burstcoin.ro/wiki/Joining-the-pool)

## I already used 1 Burst to set my account name. What can I do?
Our faucet only works for brand new accounts. If you have made transactions, you will not get free Burst this way. There two options: Ask nicely in [Discord](https://discord.gg/aKbdwJ9) (many people have been helped this way) or try to find another faucet which doesn't have this restriction.

## How much can I earn with xxx TB plotted?
There is a fair amount of luck involved, and obviously increasing your plot size had a direct effect on your income.
You can use the [Calculator](http://explore.burstcoin.ro/calculators) to get a good projection of your earnings. The **Base Target** value will be populated from the latest block, as can be seen on each block in your miner:

![https://i.imgur.com/vJnxlsb.png](https://i.imgur.com/vJnxlsb.png)

and on the pool page [http://pool.burstcoin.ro/](http://pool.burstcoin.ro/)

![https://i.imgur.com/6zEAxRj.png](https://i.imgur.com/6zEAxRj.png)

## What do the numbers mean like Shares and P.Burst in the historical section?
![https://i.imgur.com/hvJK3dz.png](https://i.imgur.com/hvJK3dz.png)
* Best Deadline = The best (shortest) deadline since we last won a block
* Total Shares = The number of shares accumulated since we last won a block
* Rounds = The number blocks passed since we last won a block
* P.Burst = Pending Burst. The amount of Burst earned since last payout.

## My P.Burst has not changed for a long time. Is it broken?
This can really depend on how much space you dedicate to your mining. If you have a relatively low amount, say less than 10TB, your rate of income is going to be fairly small compared to the larger miners. You also need to understand how the Burst is distributed when we do win the block. See: [How reward is split](https://github.com/BurstRO/pool.burstcoin.ro/wiki/How-reward-is-split)

## My P.Burst is [---] ! What does this mean?
This just means that you have not yet earned any Burst. Keep mining, it will come!

## I got an error about Fast block or corrupted file. Do I need to re-plot?
This type of error:

![https://i.imgur.com/i2f6w5O.png](https://i.imgur.com/i2f6w5O.png)

Is most commonly due to a "Fast Block", or more specifically, you submitted a deadline just at the moment where there is a new block, and so it doesn't match. If this happens rarely, it is likely that it is not a corrupt file problem.

## I'm getting an error saying the passphrase doesn't match reward recipient in my miner. What's wrong?

![https://i.imgur.com/xpAdv5l.png](https://i.imgur.com/xpAdv5l.png)

This usually happens when you have recently switched pools and setting the reward recipient has not yet been fully confirmed by the block chain. You just need to wait a little bit longer for this to happen. (10-15 minutes)