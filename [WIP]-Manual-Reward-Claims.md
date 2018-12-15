# Reward claim
The user can claim their rewards either from the UI or via RPC. The claim itself uses the same mechanisms as claims are done today when creating a block, with the exception that a) interest must be 0, and b) the claim is not in the first transaction.

Note to self: BoincBlock

# Reward minting and block creation

# Reward validation

# Tally
Right now the first transaction in the block contains the block creator's interest payment and reward claims. These values along with he CPID are transferred to a `CBlockIndex` so searching for a particular CPID can be done without loading the blocks. Since there is no longer a 1-to-1 connection between blocks and rewards with MRC the tally loop must account for the possibility of blocks containing rewards not tied to the block staker. One option is to flag for this in `CBlockIndex` so the tally knows which blocks it can be scanned as-is and which one need to be loaded from disk. 

We can assume that in the long run, many blocks will contain such transactions so the tally loop will eventually become too slow to be used in production. As such, we should probably try to phase it out so it is no longer a part of the execution path once MRC is implemented. Instead, we should rely on a running tally where we adjust the expected payout on each block connected or disconnected.
