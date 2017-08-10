Job of the StakeMiner is to search for valid kernel and create new blocks.
It received considerable development attention lately, lot was changed to a
point you may notice a difference in behavior. Let me describe how it works.

It runs in a loop in it's own thread.

```
while(!shutdown) {
  Sleep( minersleep );
  CreateCoinStake;
  CreateRestOfTheBlock
  AddGridcoinReward
  ProcessBlocks
}
```