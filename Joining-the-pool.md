This guide assumes:
1. You have a Burst account.
2. You wish to join our pool to begin mining.

# Overview
Like all things with burst, joining a pool requires a transaction, and there is a minimum transaction fee (required by the Burst network) of 1 Burst.

For brand new accounts, this can be a problem because they do not have 1 burst. This is why there are **faucets**, which are run on donations, and provide 1 Burst for free to new accounts.

# Using the faucet
**The faucet is provided for brand new accounts only. If your account has any transactions, you will not be allowed a free Burst.**

Our faucet is protected by a code, to prevent abuse. In order to get a code, you will need to join our [Discord](https://discord.gg/aKbdwJ9) server. (You will want to join anyway, because we have a great community). 

Once in one of the channels, for example #general-en, type ``!faucet``
Then the bot, BurstROBot, will provide a faucet code to you.
Next thing to do to get your free burst is go to [http://explore.burstcoin.ro/faucet](http://explore.burstcoin.ro/faucet) and enter your Burst address (BURST-XXXX-XXXX-XXXX-XXXXX) and you code, complete the Capcha, and the click "SEND ME SOME BURSTS".

Now 1 Burst is on its way to your account!

...unless you see this:

![Virgin](https://i.imgur.com/VDXEKJ1.png)

This means that the account you're trying to get Burst for has had some transactions already, and is not eligible for free Burst from this faucet.

# Joining the Pool
Now that you have at least one Burst in your account, you have the ability to join the pool. This is done by going to the following URL: [https://wallet.burstcoin.ro/rewardassignment.html](https://wallet.burstcoin.ro/rewardassignment.html)

> Note: this can be done on any wallet, even your own local one (if you have it running). For example, [http://localhost:8080/rewardassignment.html](http://localhost:8080/rewardassignment.html) will work just as well.

Now you need to fill in the Burst address of the pool (BURST-GG4B-34Y9-ZXGV-FNTNJ) into the "Reward recipient:" field (already filled in if you are using our pool's wallet) and enter your passphrase into the "Your secret passphrase:" field. Then click submit.

What this is doing is using our pool's wallet (or whichever you went to) to send an instruction to the blockchain that any time you win a block, the reward will go to the pool instead. It will take a few minutes for the transaction in the blockchain to be confirmed.

In your wallet, you should see a transaction which look something like this:

![https://i.imgur.com/eO6zGcd.png](https://i.imgur.com/eO6zGcd.png)

But the **Conf.** column will probably be "**/**" for a while. After a few blocks have passed, the "**/**" will change to a number, and then you're all set.

## Welcome to the pool!