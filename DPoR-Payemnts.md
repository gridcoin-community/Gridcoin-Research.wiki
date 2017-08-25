This document is about the
Question:
How and when to pay BOINCers their Rewards.
For discussion, please use [this issue](/gridcoin/Gridcoin-Research/issues/341).

## Current situation

When a block is minted the accrued boinc reward is paid
as whole to the minter on top of the PoS interest.
Therefore BOINCer has to wait for PoS to receive their rewards.

In an attempt to make this wait shorter, and also 
secure the blockchain no only by investors coins, magnitude
is added to miners stake weight for the kernel v3.
This was however
[found insecure](https://github.com/gridcoin/Gridcoin-Research/wiki/Stake-V8#multiplication-issue),
so it was removed in kernel v8.

User Dutch [pointed out](https://steemit.com/gridcoin/@dutch/why-i-am-very-disappointed-by-the-upcoming-v8-removal-of-the-magnitude-component-of-the-gridcoin-staking-weight)
the downsides of removal of magnitude from kernel v8.
We must work towards both shortening the time miners
must wait to get a reward and restoring their share in
securing the block chain.

## Superblock payment

The idea is to pay all boinc reward in superblock.
Or provide means of claiming the reward promised in superblock.

*Authors (Rob/Ravon?) please complete this section.

## See also

https://github.com/Erkan-Yilmaz/GRC/issues/42