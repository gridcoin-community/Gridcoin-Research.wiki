Let me put down my ideas for changes and improvements. Mostly for staking mechanism
and magnitude calculation. For discussion, please use [this issue](/gridcoin/Gridcoin-Research/issues/341).

## Coinbase transactions

Every block contains so called _coinbase_ as a first transaction. This transaction
was used to pay proof-of-work block reward, since migration to PoS the output
must be empty. The second transaction in every PoS (as in non-PoW) block is reserved
for CoinStake. Multiple inputs to coinstake are allowed, but only the first is used
to calculate proof of stake and usually only one input is filled. The first output
must be empty (why?). Second and third outputs are to same address as coins staked
from and value is sum of inputs, block fees, interest and research reward. So called 
BoincHash field is used to authorize the reward and contains Gridcoin specific keys,
values, cpid and is signed by beacon keys. This field is included not in the coinstake
transaction where all the reward is, but in the coinbase transaction which is illogical
and reason for [#303](https://github.com/gridcoin/Gridcoin-Research/issues/303).

### Coinbase proposal

I propose to merge both coinbase and coinstake transactions into one. This can save some
bytes for each block and make it easy to determine the type of reward transaction (dpor or pos)
and more details to show in wallet gui.

Of course, the PoW bug/feature [#332](https://github.com/gridcoin/Gridcoin-Research/issues/332
should be fixed in this change or sooner.

Current stake kernel:

    proofhash := H(
      RSA_WEIGHT + CoinBlock.nTime + CoinTx.nTime + CoinTx.GetHash() + CoinTxN + nTimeTx + por_nonce
    );
    if proofhash <= target then CoinStakeValid

As you can see a proof-of-work nonce is included in a
proof of stake kernel. That is extremely wrong.
And the painfully calculated stake modifier is not included.
It is not clear how the stake modifier works. Research is needed
before including it as to not create another iterable nonce.
Need to check whether the transaction hash can be used as iterable.
CoinTx.nTime is included in GetHash so it is not needed there.

Proposed CoinStake kernel:

    proofhash := H(
      CoinBlock.nTime + CoinTx.nTime + CoinTx.GetHash() + CoinTxN + nTimeTx
    );

### BoincHash structure

I also would like to see better format of the BoincHash field. Currently it is just a string with
custom separator format. Ideal would be binary serialization, or header-less XML.

## Reward calculation

Currently research reward is calculated inaccurately and changes depending on number of
days/blocks since the previous reward. If less than 10 blocks passed, the reward is zero and is
not counted as a reward at all.
Or if more than 6 months (6\*30\*1000 blks) passed or no previous reward was found, Newbie boost is used,
which I won't be covering here.

If less than 20 days (20000 blocks) passed, the reward is:

     AccrualAge * MagnitudeUnit * (PreviousMagnitude + CurrentMagnitude) / 2 coins.

If more than 20 days but less than 6 months passed, then the reward is:

     AccrualAge * MagnitudeUnit * (PreviousMagnitude + CurrentMagnitude + LifetimeAvgMagnitude) / 3 coins.

If more than 6 months, things get complicated and you will get much less reward.
Most of the time only sightly above 1 GRC.

Where AccrualAge is number of days since last reward, PreviousMagnitude is magnitude at the
time of last reward, LifetimeAvgMagnitude is supposed to be average magnitude of the
researcher over some unknown time (6 month? all time?).

As we can see the calculation is not accurate at all, especially for less often staking 
miners with low balance. Temporary increase or dips in magnitude are not taken into
account. If a NN glitch occurs and individual magnitude goes well up (or down) and the user 
has the luck to stake, he is rewarded with too high (or low) amount.

And we can also see that the Savings account was a rumor. No owed reward is saved.
RSA Fulfilment percent is not included in the calculation. Once a reward is staked, all
past under/over payments are forgotten.

### Reward proposal

Therefore I propose to calculate reward from weighted average of magnitudes in
superblock since previous reward. More detailed in the following formula:

    reward := Sum[i](
      superblock[i].mag[cpid] * min(0, 
        min(superblock[i+1].time, this.time) -
        superblock[i].time
      )
    ) * MagnitudeUnit;

where *prev* is previous reward transaction,
*i* goes from the superblock that precedes *prev* to the current superblock,
time of not-yet-staked superblock is assumebd to be in infinity.

## Magnitude calculation

Researchers magnitude is calculated in the Neural Network
(which is not a neural network, just a silly name).
Individual magnitude is average of all his magnitude in all projects.
Magnitude in a project is current Recent Average Credit of individual
divided by RAC of team Gridcoin in that project.

    IndPrjMag := (IndPrjRAC / TeamPrjRAC) / ProjectCount * Const
    Magnitude := Sum[i]( IndPrjMag[i] )

Which is equivalent to:

    IndPrjMag2 := (IndPrjRAC / TeamPrjRAC) * Const
    Magnitude := Avg[i]( IndPrjMag2[i] )

Usage of RAC in mag calculation may cause issues because:
Different projects decay rac differently.
When a project stats are not updated the rac stays same, thus magnitude is
calculated wrong and too much reward is distributed. When a project goes
offline, magnitude falls to zero.

### Magnitude proposal

I propose to replace recent average credit with difference in total credit.
And add a check for zero or negative team credit difference.
This way all contribution is preserved.
The superblock format must be changed for this to work.

    CreditDif = TotalCredit - prev.TotalCredit
    IndPrjMag := (IndPrjDif / TeamPrjDif) * Const
    Mag := Avg[i]( IndPrjMag[i] )

This will become more clear when a working prototype is created.

(TomasBrod's NN participant proposal moved to [[DEV Neural Network]])
(TheCharlatan's Beacon proposal moved to [[DEV CPID Ownership]])
(TomasBrod's Beacon Minting proposal moved to [[DPoR Payments]])

## Kernel Note

On [Nova-Coin wiki](/novacoin-project/novacoin/wiki/Kernel) is this note:

> Neither block nor transaction hash should be used here as they can be
> generated in vast quantities so as to generate blocks faster, degrading
> the system back into a proof-of-work situation.

The idea behind
that attack is that attacker can modify the previous block if was staked
by him as legitimate PoS to make the hash good for next stake.

When one entity is able to stake more than 10 consecutive block it is
possible to execute double-spend attack. And the main problem of 
using any kind of age (coin*age or reward=magnitude*days) is that one
can create many accounts with small initial weight than go offline
to acquire more weight by age and then come back and stake them all.
This consecutive block attack is prevented by requiring some
standard PoS (non age affected) blocks between the new ones.
