# Basics
When the pool wins the block, the Burst reward is split according to the current distribution of shares. If the pool does not win, then each miner's best deadline is used to award shares to them.

# In depth
Miners in the pool earn Burst when the pool wins a block.
The block reward(payment for the block) is split **50%/50%** between current and historic shares.

**Current** shares are calculated based on the best deadline that each miner reported to the pool for the **current block**.

**Historic Shares** are calculated in the exact same way, so the pool tracks all deadlines for all **historic blocks**.

If the pool does not win a block on the current round then the current share of Burst will be zero for each miner.
The historic share will be recorded to include the new deadline of each miner.

If the pool wins a block, miners earn their current share + the historic share.

# Example:
Here is a small extract from the log, showing distribution of Burst.
This block had a total reward of **1220** and fee of **43**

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

So for the winning block, the amount allocated to the miners who submitted a deadline for it, is **1263*50% = 631.5**.
This **631.5** is distributed proportionally to the deadlines submitted for this block.

The remaining **631.5** (1263-6315) Burst are handled in the same way. The distribution is proportional to the deadline for each miner for the historic blocks. **These are the historic shares**. The 50-50 split continues for each historic block, until all remaining Burst has been allocated.
1. 631.5*50%=**315.75** -> distributed according to shares, leaving 315.75 for the next block (631.5-157.875)
2. 315.75*50%=**157.875** -> distributed according to shares, leaving 157.875 for the next block (315.75-157.875)
3. 157.875*50%=**78.9375** .... and so on until all Burst is allocated.

Really, after 10 history blocks, the allocation is very small, and hardly worth considering.


