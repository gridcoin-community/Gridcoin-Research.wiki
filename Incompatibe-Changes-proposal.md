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

## Neural network providers

Currently neural network (NN) is implemented only for Windows wallets. All
NN nodes regularly download user statistics from project servers. This is
not problem yet, but may place too large load on the servers when NN
is installed on more nodes or more people join the network.

There was some discussion in issue [#212](https://github.com/gridcoin/Gridcoin-Research/issues/212)
on how to scale the data gathering
phase back. I believe that NN should run only on subset of active nodes and
this subset should be determined fair and dynamic.

### Data Gathering proposal

The main questions are:
* how to determine the subset of nodes
* secure voting on NN data
* who is allowed to stake the superblock

I propose a new superblock voting and staking mechanism. It works in
three periods: registration, voting and staking period.

* Target for superblock is 24 hours (1000 blocks).
* 4 hours (160) for voting
* 20 minutes (15) wait
* reserved 20 minutes (15) for staking period
* 10 hours (410) wait
* avgerage 9.5h (400) randomized delay

It is expected the moment of processing stats data will drift over time
and allow nodes that are not 24/7 to participate. Must be tested.

#### Registration period

Nodes that wish to participate must stake a standard PoS block during
a *registration period*. A public key (beacon key can be reused) is
included in the registration stake. The ProofHash is hashed again with
a constant and the registration is only valid, if this hash is less than
a registration difficulty target, thus further limiting the number
of registered nodes.
Invalid registration is still a valid block with valid rewards.

    PH2 := H(C2 + ProofHash)
    if PH2 < RegTarget then ValidRegistration

Some may see this as attempt to centralize magnitude calculation, but
that is not the intention. Anyone has a fair chance to get selected for
voting and production of superblock data if he manages to stake with the
right proofhash. It is expected that the registration difficulty will be
low so almost all coin stakes will be valid registrations.

#### Data gathering and Voting period

Voting period is started by a special PoS block. This block is only
special if 10 or more hours (410) passed since superblock and a second
proofhash (PH3) is less than target. This PH3 is calculated like PH2
in the previous section, but with different constant C3.
Difficulty target for PH3 is set constant to 1/550.
This luck-factor is included to make data-gathering less regular. 

| blocks since superblock |  probability that period already started |
|--:|:--|
| 400| 0%  |
| 600| 37% |
| 800| 62% |
|1300| 90% |

The *voting period* is initiated
network-wide at the same time. All registrations are evaluated
and the registered nodes start downloading
stats data from project servers. This may seem wrong, to initiate at the
same time, but it is the only way to ensure the stats don't change much.
As soon as node hash finished extracting and processing the data into
a sharable form, it sends a *vote transaction*.

Normal transaction to a burn address was chosen as it is fast and
multiple can fit in one block. The burn can be set higher for
additional peace of mind.

The vote transaction should contain hash of the superblock and must be
signed with the key used in registration.
To prevent nodes from capturing other votes and just sending the
trending hash without actually processing the stats, the vote is
composed as follows:

     Vote1 := H(C1 + H(data)) + RegBlk + H(RegBlk + RegMerkle + H(data))
     Vote := Vote1 + Sign(Vote1,RegSecret)

where plus is concatenation, _H_ is sha256, _C1_ is constant,
_RegBlk_ is hash of the registration block, _RegMerkle_ is merkle root
of the registration block, data is the serialized superblock data,
_Sig_(data,key) is signature function and
_RegSecret_ is the secret key used in registration.

I thought about using the same coins as in registration stake to save few
bytes on the signature but realized that staked coins must mature first.
 
#### Superblock Staking period
The *voting period* is ended after 160 blocks passed (~4 hours) and
after 15 more blocks a *staking period* is initiated. In this period,
the superblock should be staked. Only superblock matching the most popular
vote and signed with the registration keys is allowed.

Number of total registered nodes, wining votes and all other votes is
also recorded
alongside the superblock (not hashed, but still signed and checked).
From the numbers a new registration difficulty target is calculated.

To decrease the delay, superblock staking is performed with registration
block hash instead of coin UTXO and at a difficulty calculated from
the number of winning votes (kernel below).
This paragraph may evoke some mistrust, but
it becomes clear after reading about research beacon staking.

    ProofHash = H( RegBlk + RegMerkle + StakeModifier + nTimeTx );
    Target = f(NumOfWinnigVotes)
    if ProofHash < Target then ValidSuperblockStake

It is not important who stakes the superblock: it is only one block so
the network won't be disturbed as much by adversary node not including
transactions and hash of the data is already predetermined by votes.

Immediately after staking a superblock, the *staking period* is ended.
No more superblock are allowed outside of that period. After one
registration period, immediately starts another one for the next iteration.

The node that staked a superblock receives a block reward. Other nodes
that placed a winning vote (voted for sb that was then staked) also receive
a reward, but later, in a coinstake transaction. The amount of both rewards
should be wisely chosen or even can be made calculated from difficulty etc.

## Kernel Note

On [Nova-Coin wiki](/novacoin-project/novacoin/wiki/Kernel) is this note:

> Neither block nor transaction hash should be used here as they can be
> generated in vast quantities so as to generate blocks faster, degrading
> the system back into a proof-of-work situation.

The idea behind
that attack is that attacker can modify the previous block if was staked
by him as legitimate PoS to make the hash good for next stake.

## DPoR Staking weight-boost

As we know, researcher's' beacons last for six months. Reward not claimed
during that time is destroyed. New users, or users with low balance
might not make a stake in the 6 months limit therefore loosing reward.

I propose that in addition to coins, one can stake the beacon keys with
different difficulty and research based weight. The kernel is in the
formula below, but we need to talk about weight computation more.

    ProofHash = H( BeaconTx.GetHash() + StakeModifier + nTimeTx );

TODO

Weight for this kind of stake is equal to owed amount for
research contribution scaled by constant.
The difficulty is set same as PoS difficulty.
There must be at least 10 regular PoS blocks between blocks of
this kind. One CPID/beacon is allowed to stake only if the last
reward (either via standard PoS or this beacon stake) was more than
1200 blocks ago.
