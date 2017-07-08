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
* 14.5 hours (600) wait
  * 4 hours (160) for voting
  * 20 minutes (15) wait
  * reserved 20 minutes (15) for staking period
* avgerage 9.5 hours (400) randomized delay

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

#### Data gathering initiation

Voting period is started by a special PoS block called *initiation block*.
This block is only special if 14.5 or more hours (600) passed since
the previous initiation block and a second
proofhash (PH3) is less than target. This PH3 is calculated like PH2
in the previous section, but with different constant (C3).
Difficulty target for PH3 is set constant to 1/500.
Probability of initiation block being already staked after 
specific amount of blocks is in the table below.
This luck-factor is included to make data-gathering less regular. 

| blocks since |  probability |
|--:|:--|
| 600| 0%  |
| 800| 33% |
|1000| 55% |
|1400| 80% |
|2000| 94% |

The values presented above are only suggestions. It can be changed to
less-random or more random if necessary.

#### Data gathering and Voting period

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

There is a possibility of never staking the superblock, caused by
network not reaching vote consensus
or all nodes with the popular vote going offline.
Missing superblock is bad for the network, but it is not expected
to happen often. But in that case, a new attempt will be made next day.


The node that staked a superblock receives a block reward. Other nodes
that placed a winning vote (voted for sb that was then staked) also receive
a reward, but later, in a coinstake transaction. The amount of both rewards
should be wisely chosen or even can be made calculated from difficulty etc.

## Beacons

Currently the main problem with the beacons is that when a client moves its funds from one wallet to another it also needs to dump its private keys and reimport them to its new wallet. This is not safe, and a hassle for the user. Also beacons are currently deleted by a single user, which is not optimal. It could be solved by the following scheme:

A new beacon address is generated, with its private and public key hardcoded into the wallet. Every client imports this key into their wallet. (not sure if the importing part is a good idea yet, since it may bloat the wallet, incoming transactions can be hidden in the gui from the user though.)

To register a CPID, a client makes a transaction to the beacon address with the boinchash tag. The new UTXO on the beacon is claimed by the miner for himself, as a reward for accepting the beacon. 

The client then makes a second transaction with a 1 of 2 multisig. A network rule is then enforced, that no transaction from the Beacon Key may be included in a block, if less than 6 months of blocktime have passed since the creation of the UTXO.

This concludes the registration process. Once the 6  months are over the miner mining the next block spends the transaction to himself and invalidates the beacon again. 

To readvertise its CPID before its invalidation the client just goes through the whole process again, using the same pubkey
as before, and thus invalidates the previous registration instance. As long as both are valid, an UTXO with 1 of 2 preceded by a spend to the beacon, the CPID counts as registered. 

Now comes the interesting part: To migrate a CPID to another wallet, the client spends its 1 of 2 multisig to his new wallet. The CPID is then marked as booked, until it is claimed, or erased again after a further 6 months. A CPID can only be claimed by the same procedure as above using the pubkey of the address to which the CPID was transfered to. 

The implementation would be quite involved, but afterwards beacons would be completely decentralized and users could easily
change their CPIDs from one wallet to another. For the transfer a button in the gui could be made that would clearly instruct the user what to do. 

The timelock could also be implemented using BIP-65. The transaction script would then read:
```javascript
IF
    <now + 3 months> CHECKLOCKTIMEVERIFY DROP
    <User pubkey> CHECKSIGVERIFY
ELSE
    <Beacon pubkey> CHECKSIGVERIFY
ENDIF
```

The user then hashes the script, encodes it as a P2SH address and sends it out. The user can redeem the beacon again with the following scriptSig: 
```javascript 
0 <User signature> 0
```
After 6 months have passed, a miner can also redeem the transaction output the user created with the following, thus eliminating the beacon again
```
0 <Beacon signature> 1
```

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

It was already suggested to use research-age for PoS weight boost
but that can be exploited. There are two problems: UTXO multiplication
and age collecting (bunkering?).

Currently Magitude is added to value of every stakable UTXO. If one has
more UTXOs the weight is added multiple times. Thus attacker can
increase stake probability by creating a lot of addresses.

WIP (clean, reorder, expand)

I propose that in addition to coins, one can stake the beacon keys with
different difficulty and research based weight. The kernel is in the
formula below, but we need to talk about weight computation more.

    ProofHash = H( BeaconTx.GetHash() + StakeModifier + nTimeTx );

Weight for this kind of stake is equal to owed amount for
research contribution scaled by constant.
The difficulty is set same as PoS difficulty.
There must be at least 10 regular PoS blocks between blocks of
this kind. One CPID/beacon is allowed to stake only if the last
reward (either via standard PoS or this beacon stake) was more than
1200 blocks ago.

When one entity is able to stake more than 10 consecutive block it is
possible to execute double-spend attack. And the main problem of 
using any kind of age (coin*age or reward=magnitude*days) is that one
can create many accounts with small initial weight than go offline
to acquire more weight by age and then come back and stake them all.
This consecutive block attack is prevented by requiring some
standard PoS (non age affected) blocks between the new ones.

What is rewarded in this new block is not in standard PoS blocks.
Established miners are expected to have high balance
and thus get all reward from PoS.

This disscussion will be removed.

> TomasBrod: Oh Honorable gridcoin room. I would like to ask you something (technical)
> TomasBrod: What do you think about letting other than PoS blocks into the chain, say max 1 of 10, with weight based on owed research rewards.
> glitchout01: I'm new to the discussion but I believe there is discussion on this already
> TG13088: @TomasBrod .. what would these other blocks be used for?  Or are you just looking at a prioritization mechanism?
> TomasBrod: TG13088: other kind of block. PoS weight depends on balance, with the new block weight depends on research contribution.
> TomasBrod: To pay miners with low balace faster
> glitchout01: @TG13088: @TomasBrod but how would you weigh the "miners" to keep the block generation distributed
> TomasBrod: Current mechanism is exploitable. There is option to ditch magnitude boost completly (PoS only).
> glitchout01: If you use a system similar to the pos with a timeout then you have the same wait time that you already have.
> TomasBrod: Weight based on owed research reward amount
> TomasBrod: It was suggested to use research-age for PoS boost, but that can be exploited
> TomasBrod: by creating a lot of cpids, going offline to build weight and then stake them all
> glitchout01: So essentially you are describing a PoS where the owed amount is your "unit to stake"
> TG13088: Hmm!  Gotta think on that a bit ... first thought would be a concern about a duplication of rewards (new block versus PoS block) but that is just a "knee jerk" ... have to think on it a bit more
> confuest: :-)
> TomasBrod: more than 10 consecutive blocks by same person -> possibility of double-spend attack
> glitchout01: It is a thinker.  Not a bad idea.  I agree with TG13088 on needing to study more.
> TomasBrod: TG13088: No duplication. What is rewarded in this is not in PoS.
> TG13088: Oh, OK
> TomasBrod: Established miners are expected to have high balance and thus get all reward from pos.
> TomasBrod: And that consecutive block attack is closed by requiring some standard PoS in between
> glitchout01: Should also look into taking project size into account to try to distribute work cross network
> glitchout01: Just a thought
> TomasBrod: glitchout01: Do you mean a weighted whitelist?
> glitchout01: Yes and no.
> TG13088: Uh Oh!, I think "brain strain" is starting to set in for me :-P
> glitchout01: I'm describing taking a dynamic read of "processing power" from the project and using it to inversely balance the algorithms for your "alt-block"  that way it harbors distribution cross projects.
> glitchout01: E.g. smaller projects pay more for same work
> glitchout01: I hear ya TG13088.  Typing this between customers.  Lol
> TG13088: Unfortunately glotchout01, the credits earned per WU are set ny the project and not by Gridcoin
> glitchout01: I know. I'm talking about using a api to pull project stats at block generation and using that to weigh who generates it. Among other factors. Thus they get the payout. And statisticly it would go to smaller projects as much or more than large ones.
> TomasBrod: glitchout01: All block data must be verifiable even long after and projet stats change. But we can pull this info from a superbock.
> glitchout01: No idea how to implement that. Just the had the idea.  Lol
> TomasBrod: Like: Project A has 100 team members and B 10000. and you suggest that number of project A rewards should be similar to B?
> TG13088: @glitchout01 ... think of the blockchain as a ledger book and when audit time comes, you have to have all the info in it to justify your calculations.
> TomasBrod: Exactly.
> glitchout01: Yes to TomasBrod.
> glitchout01: But you can encode the snapshot of those stats at time of generation into the block as well to verify historicly.
> glitchout01: So when others confirm they can reference it
> TomasBrod: That is kind of what it is currently. Reward grc amount is split equal between all projects.
> glitchout01: But I'm not so much saying to split the reward.  I'm saying to use that info to weigh individual "effort spent" when deciding who would mint your nonPoS block
> glitchout01: Then again I may be talking about something impossible.  Just was trying to help expand on your idea. TomasBrod
> TomasBrod: glitchout01: Yes. That is definitely something to think about.
> glitchout01: TomasBrod: yay a noob got something right LOL
