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

## This pool is 80-20 split. Doesn't this hurt the small miners?
In the past, many miners asked, "I solved a block , why I didn't get anything except some pending?". This was a question which seemed to be asked every 10 blocks with 50-50.

Some investigation was need to determine the best ratio and the target was to have some instant pay for any miner when a block is solved.

First we tried 60-40, and only the big big miners got some instant pay.

So we tried 70-30, and medium miners (~80TB) started to get some.

But the best was on 80-20, where small miners (10-30TB) also get some instant pay on solving the block.

We also tested 90-10 with very bad results.

So the final setting that we decided to stay on for now is 80-20 which is good for all, and helps to keep the pool on 2nd place on the world, with the best payments from all pools, for all miners.

## I'm getting an error saying the passphrase doesn't match reward recipient in my miner. What's wrong?

![https://i.imgur.com/xpAdv5l.png](https://i.imgur.com/xpAdv5l.png)

This usually happens when you have recently switched pools and setting the reward recipient has not yet been fully confirmed by the block chain. You just need to wait a little bit longer for this to happen. (10-15 minutes)