# Basics
When the pool wins the block, the Burst reward is split according to the current distribution of shares. If the pool does not win, then each miner's best deadline is used to award shares to them.

# In depth
Miners in the pool earn Burst when the pool wins a block.
The block reward(payment for the block) is split **80%/20%** between current and historic shares.

**Current** shares are calculated based on the best deadline that each miner reported to the pool for the **current block**.

**Historic Shares** are calculated in the exact same way, so the pool tracks all deadlines for all **historic blocks**.

If the pool does not win a block on the current round then the current share of Burst will be zero for each miner.
The historic share will be recorded to include the new deadline of each miner.

If the pool wins a block, miners earn their current share + the historic share.

# Example:
Here is a small extract from the log, showing distribution of Burst.
This block had a total reward of **1220** and fee of **5**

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

So for the winning block, the amount allocated to the miners who submitted a deadline for it, is **1225*80% = 980**.
This **980** is distributed proportionally to the deadlines submitted for this block.

The remaining **245** (1225-980) Burst are handled in the same way. The distribution is proportional to the deadline for each miner for the historic blocks. **These are the historic shares**. The 80-20 split continues for each historic block, until all remaining Burst has been allocated.
1. 245*80%=**196** -> distributed according to shares, leaving 49 for the next block (245-196)
2. 49*80%=**39.2** -> distributed according to shares, leaving 9.8 for the next block (49-39.2)
2. 9.8*80%=**7.84** .... and so on until all Burst is allocated.

Really, after 5 history blocks, the allocation is very small, and hardly worth considering.


