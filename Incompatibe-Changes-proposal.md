Let me put down my ideas for changes and improvements. Mostly for staking mechanism
and magnitude calculation.

## Coinbase transactions

Every block contains so called _coinbase_ as a first transaction. This transaction
was used to pay proof-of-work block reward, since migration to PoS the output
must be empty. The second transaction in every PoS (as in non-PoW) block is reserved
for CoinStake. Multiple inputs to coinstake are allowed, but only the firs is used
to calculate proof of stake and usually only one input is filled. The first output
must be empty (why?). Second and third outputs are to same address as coins staked
from and value is sum of inputs, block fees, interest and research reward. So called 
BoincHash field is used to authorize the reward and contains gridcoin specific keys,
values, cpid and is signed by beacon keys. This field is included not in the coinstake
transaction where all the reward is, but in the coinbase transaction which is illogical
and reason for #303.

### Coinbase proposal

I propose to merge both coinbase and coinstake transactions into one. This can save some
bytes for each block and make easy to determine type of reward transaction (dpor or pos)
and more details to show in wallet gui.

### BoincHash proposal

I also would like to see better format of BoincHash field. Currently it is just string with
custom separator format. Ideal would be binary serialization, or header-less XML.

## Reward calculation

Currently research reward is calculated inaccurately and changes depending on number of
days/blocks since previous reward. If less than 10 blocks passed, reward is zero and is
not counted as a reward at all.
Or if more than 6 months (6*30*1000 blks) passed or no previous reward was found, Newbie boost is used,
which I won't be covering here.

If less than 20 days (20000 blocks) passed, the reward is:

     AccrualAge * MagnitudeUnit * (PreviousMagnitude + CurrentMagnitude) / 2 coins.

If more than 20 days but less than 6 months passed, then the reward is:

     AccrualAge * MagnitudeUnit * (PreviousMagnitude + CurrentMagnitude + LifetimeAvgMagnitude) / 3 coins.

Where AccrualAge is number of days since last reward, PreviousMagnitude is magnitude at the
time of last reward, LifetimeAvgMagnitude is supposed to be average magnitude of the
researcher over some unknown time (6 month? all time?).

As we can see the calculation is not accurate at all, especially for less often staking 
miners with low balance. Temporary increase or dips in magnitude are not taken into
account. If a NN glitch occurs and individual magnitude goes well up (or down) and he
has the luck to stake, he rewarded with too high (or low) amount.

And we can also see that the Savings account was a rumor. No owed reward is saved.
RSA Fulfilment percent is not included in calculation. Once a reward is staked all
past under/over payments are forgotten.

### Reward proposal

Therefore I propose to calculate reward from weighted average of magnitudes in
superblock since previous reward. More detailed in the following formula:

    reward := Sum[i](
      superblock[i].mag[cpid] * min(0, 
        min(superblock[i+1].time, this.time) -
        superblock[i].time
      )
    );

where *prev* is previous reward transaction,
*i* goes from the superblock that precedes *prev* to the current superblock.

## Magnitude calculation

Researchers magnitude is calculated in the Neural Network
(which is not a neural network, just a silly name).
Individual magnitude is average of all his magnitude in all projects.
Magnitude in a project is current Recent Average Credit of individual
divided by RAC of team gridcoin in that project.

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

## Neural network providers

Currently neural network (NN) is implemented only for windows wallets. All
NN nodes regularly download user statistics from project servers. This is
not problem yet, but may place too large load on the servers when NN
is installed on more nodes or more people joining the network.

There was Some discussion in issue #212 on how to scale the data gathering
phase back. I believe that NN should run only on subset of active nodes and
this subset determined fair and dynamic.