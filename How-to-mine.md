**This guide assumes that you are plotting and mining in Windows.**

# Overview
Burstcoin mining consists of two parts:
1. Plotting
2. Mining

**Plotting** is the process of creating plot files which are composed of pre-calculated solutions to the blocks, with varying **deadlines**.

**Mining** is the process of receiving block information from the blockchain, and then hunting through all avaiable plot files to find solutions. Each solution has a **deadline**, and the shortest **deadline** found by all miners is the one which wins the block.

# Plotting
## Numeric Account ID
In order to associate the plot files with your Burst account, you will need to obtain your numeric burst address. (This is simply a numeric representation of your Burst account). You can get is by left-clicking your Burst account number in your wallet, and choosing the "Copy Numeric Account ID" option. It will then be copied to the clipboard.

You can also go to [http://explore.burstcoin.ro/](http://explore.burstcoin.ro/) and search for your BURST-XXXX-XXXX-XXXX-XXXXX address, or even go directly to http://explore.burstcoin.ro/address/BURST-XXXX-XXXX-XXXX-XXXXX

## Nonces
Each plot file consists of many "nonces". Each nonce is 262144 bytes long. By multiplying this with the number of nonces you get the plot file size. Or, if you know what size you wish the file to be you can divide that by this, to get the number of nonces. What nonces actually are is beyond the scope if this guide (See: [Technical and Reference Documents](https://github.com/BurstRO/pool.burstcoin.ro/wiki/Technical-and-Reference-Documents) for more information), however it is important that no two files contain the same nonces. This is very wasteful.

## Using TurboPlotter
[https://blackpawn.com/tp/](https://blackpawn.com/tp/)

### Non overlapping plot files
As stated earlier, having the same nonces in multiple files is extremely wasteful, but it can be avoided by choosing the appropriate 
``Note that there is no need to add 1 to the next starting nonce. This is because 2000000 nonces starting from 0, is 0 to 1999999, so the next starting nonce is 2000000.``

This will prevent any overlaps between the plotfiles.

# Mining
Now that we have some plots, we need to begin mining!

## Scavenger miner
[https://github.com/PoC-Consortium/scavenger/releases/tag/1.7.8](https://github.com/PoC-Consortium/scavenger/releases/tag/1.7.8)

### Configuring the miner to mine for the pool
Even though our account has the reward recipient set for the pool, we need to make sure that the miner is sending the deadlines to the correct place, and is also able to find the plot files.

Pay attention to the hostnames (pool.burstcoin.ro) and ports (8080), and also note that your Windows paths require double \\ (\ is an escape character). 

Once this is configured, you can start the miner.

You should see the correct pool address in light blue, and also a listing of the plot file directories:
![https://i.imgur.com/MJlUAeD.png](https://i.imgur.com/MJlUAeD.png)

When you get new blocks and the miner mines them, you should check for some text like this:
![https://i.imgur.com/APhzvFT.png](https://i.imgur.com/APhzvFT.png)

Here the dark green means the miner has found a deadline.
Blue means it has sent the deadline to the pool.
Light green means that the deadline has been confirmed by the pool.

Here care must be taken to ensure that the URLs are correct (**http://pool.burstcoin.ro:8080**) for **miningInfo** and **submission**, and also note that your Windows paths require double \\ (\ is an escape character).

Once this is configured, you can start the miner.

