On this page I would like to collect, what does the Neural Network do. Please contribute if you can.

The NN plays important role in research reward distribution. It runs only on Windows nodes. Source code is available
in repository path [/contrib/Installer/boinc/boinc](/gridcoin/Gridcoin-Research/tree/master/contrib/Installer/boinc/boinc) it is in Visual Basic dotNet.

Is it really a [Neural Network](http://en.wikipedia.org/wiki/Artificial_neural_network)? What type? Should the name be changed to prevent confusion?

## Overview

Nodes running the NN periodically download exported statistics from boinc servers. This data is then serialized into some unknown format and hashed. The hash is published to network as NeuralHash. Based on numbers of nodes publishing a given neural hash, the network selects one as the popular neural hash. Every day, then neural network data is included into the superblock. Other nodes check whether the data in the pending match the popular neural hash and only then accept the superblock.

First you send a beacon and then you wait to be included into NN. (verify)

## Data sources

The block-chain: Project beacons and user beacons are loaded from the block-chain. User beacons last for 6 months. Project beacons are issued and signed by [Rob](/gridcoin) and [CustomMiner](/grctest). Previous superblock data are not used. Data is not shared among NN nodes, but a change is being prepared to allow sharing.

Individual project exported stats: Downloaded as gzipped XML file from the project web via HTTP or HTTPS.
Due to large size of the xml NN syncing is quite slow.

Project (url) | compressed | uncompressed | user count
------------- | ---------- | ------------ | ----- 
[SETI](http://setiathome.berkeley.edu/stats/) | 105MiB | 499MiB | 1.6Mi
[WCG](https://www.worldcommunitygrid.org/boinc/stats/) | 34MiB | 155MiB | 511ki

## Superblock Contents

What follows are unpacked superblock contents of a superblock. Newlines and '--snip--'
markers were added for easier viewing. The contents are stored inside a `hashboinc` field
of first transaction. The block type is DPoR. We can see that the format is almost XML.
XML DTD and root element were omitted to (probably) save space.

```
<AVERAGES>amicable numbers,94000,9414285.71;asteroids@home,12666.67,3495714.29;
citizen science grid,16166.67,1552857.14;collatz conjecture,603333.33,103170470;
cosmology@home,2440,313333.33;einstein@home,53333.33,19586700;enigma@home,520,83333.33;
gpugrid,250000,43730690;leiden classical,1560,206000;lhc@home classic,1560,379333.33;
milkyway@home,26500,8182857.14;moowrap,75000,12478310;nfs@home,8760,849333.33;
numberfields@home,12666.67,1225714.29;primegrid,81333.33,15537340;
rosetta@home,3240,1075714.29;seti@home,4840,2244285.71;srbase,15500,1227142.86;
sztaki desktop grid,1560,95666.67;theskynet pogs,8280,1490000;tn-grid,7480,554666.67;
universe@home,1840,324000;vgtu project@home,5800,528000;
world community grid,2440,951333.33;yafu,3400,210666.67;yoyo@home,3080,491333.33;
NeuralNetwork,2000000,20000000;
</AVERAGES><QUOTES>btc,0;grc,0;</QUOTES><MAGNITUDES>0073338faeaf0ee045a97ce0e09c8c39,0;007b76793e25af64dc29d68b5347ee7f,30;
009b415d69801a2f9182069b9257f410,145;00bcd811d3f0ba9970189c7ffcb1f727,1;
0134f29bfd77fc4bd445e6dcc3ee18df,1;014135e5cb2ebf8f283d1d1655151287,1;
015baf274dd9265b1c53d6aa064cface,2800;015bdd896fd7e0394d5148e93da2f7de,60;
016f6304bcb3dfe119177dfa66fb50ee,14;0180d21299ca17267b6cf734c9d05884,1320;
01a499929b07373568b3eea3b3afe75e,55;01d77694989d3af771ee2c2bc3cdb41b,5;
01ed06c6ea330e0f215ae80b58217d52,110;01f7a0f8b60fe3ebd799122ebe08043e,80;
--snip--
0,15;0,15;0,15;0,15;0,15;0,15;0,15;0,15;
--snip--
</MAGNITUDES>
```

Element `MAGNITUDES` contains semicolon separated list of all researchers consisting of two comma separated fields:
- CPID
- magnitude

There are number of strange researcher entries with zero cpid and magnitude 15. That is apparently result of code from function UnpackBinarySuperblock [main.cpp]. Comment in the code says: Append zero magnitude researchers so the beacon count matches.

Element `AVERAGES` contains semicolon separated list of all white-listed projects consisting of three comma separated fields:
- short project name
- Project_Avg_RAC
- Project_Total_RAC

Meaning of the two numbers was guessed by comparing values from output of RPC `execute explainmagnitude2`. The values differ sightly (1601428.57 vs 1552857.14 for csg)

## Improvements

- Vulnerability to Sybil attack?
- avoid downloading team.gz
- reduce load on the servers
- calculate magnitude from difference in total credit
  - exported stats RAC might be old
- use actual binary representations in binary superblocks to reduce sizes

### Sybil Attacks

A Sybil attack could be diverted by publishing the hash as part of a transaction. The transaction value could be balanced in a way to make an attack unfeasible. For example limitOfAttainablePORGRC/numberOfBeacons.

## RAC calculation considerations

When a project is offline or does not update it's exported stats, NN keeps using
the old values of User and Team RAC. This results in 
free mag if the project is actually down or wrong mag if only the
stats are wrong.

## Scalability Considerations

- dropping the team requirement
- each researcher takes 18 bytes in superblock
- [#121](../issues/121)
- [#212](../issues/212)

Currently neural network (NN) is implemented only for Windows wallets. All
NN nodes regularly download user statistics from project servers. This is
not problem yet, but may place too large load on the servers when NN
is installed on more nodes or more people join the network.

There was some discussion in issue [#212](https://github.com/gridcoin/Gridcoin-Research/issues/212)
on how to scale the data gathering
phase back. I believe that NN should run only on subset of active nodes and
this subset should be determined fair and dynamic.
The other alternative is to have trusted nodes, voted by community or selected by admin.

(old TomasBrod proposal removed)

## Porting to Linux

Preferably rewrite to C++. Ravon opened [a Task](../issues/289) on it.

[BullShark](/3ullShark) adapted the current NN code to dotNET core,
which is cross platform.
The results are [in this repo](/3ullShark/Gridcoin-Research/tree/dotnetcore)
and also [this wiki page](VB.NET-Neural-Network-Implementation-Details-to-Help-Porting-to-C)

## Dynamic Withess Participation  proposal (TomasBrod)

The main questions are:
* how to determine the subset of nodes
* secure voting on NN data
* who is allowed to stake the superblock

I propose a new superblock voting and staking mechanism. It works in
three periods: registration, consensus and staking. The whole process
including the stats block production is separate for each project.
This is to prevent one misbehaving project to delay consensus.

Note that I intentionally don't talk about the actual contents of
the stats data. It may be magnitude or credit delta, total credits,
rac or something else.

### Registration

Nodes that wish to participate must stake a standard PoS block
before data gathering begins for a project.
A public key (beacon key can be reused) is
included in the registration stake. The ProofHash is hashed again with
a constant and the registration is only valid, if this hash is less than
a registration difficulty target, thus further limiting the number
of registered nodes.
Invalid registration is still a valid block with valid rewards.
Registration that is late for one period, automatically
applies for the next one.

    PH2 := H(C2 + ProofHash)
    if PH2 < RegTarget then ValidRegistration

Some may see this as attempt to centralize magnitude calculation, but
that is not the intention. Anyone has a fair chance to get selected for
voting and production of superblock data if he manages to stake with the
right proofhash. It is expected that the registration difficulty will be
low so almost all coin stakes will be valid registrations.

### Data gathering initiation

Data gathering and Voting for a project
is started by a standard PoS block called *initiation block*.
This block is only special if 14.5 or more hours (600) passed since
the previous initiation block and a second
proofhash (PH3) is less than target. This PH3 is calculated like PH2
in the previous section, but with different constant (C3).
Difficulty target for PH3 is set constant to 1/500.
Probability of initiation block being already staked after 
specific amount of blocks is in the table below.
This luck-factor is included to make data-gathering less regular. 

Set of user beacons and registered nodes is frozen
with the *initiation block*. After 6 more blocks,
registered nodes start downloading the stats data
network-wide at the same time.
This may seem wrong, to initiate at the
same time, but it is the only way to ensure the stats don't change much.

| blocks since |  probability |
|--:|:--|
| 600| 0%  |
| 800| 33% |
|1000| 55% |
|1400| 80% |
|2000| 94% |

It is expected the moment of processing stats data will drift over time
and allow nodes that are not 24/7 to participate.
The values presented above are only suggestions. It can be changed to
less-random or more random if necessary.

### Consensus Voting

Consensus voting is enabled at the same time as data gathering.
As soon as node has finished extracting and processing the data into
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
 
### Stats block Staking

When 70 blocks pass after *initiation block*, staking of stats block
for the project is enabled and further voting is disabled.
Aftr that block is staked, the period ends preventing double superblock.

The stats data contents must match the most popular vote and
the block must be signed with the registration key.

Number of total registered nodes, wining votes and all other votes is
also recorded
alongside the superblock (not hashed, but still signed and checked).
From the numbers a new registration difficulty target is calculated.

To decrease the delay, superblock staking is performed with registration
block hash instead of coin UTXO and at a difficulty calculated from
the number of winning votes (kernel below).
This paragraph may evoke some mistrust, but
it becomes clear after reading about research beacon staking.

    ProofHash = H( RegBlk + StakeModifier + nTimeTx );
    Target = f(NumOfWinnigVotes)
    if ProofHash < Target then ValidSuperblockStake

It is not important who stakes the superblock: it is only one block so
the network won't be disturbed as much by adversary node not including
transactions and hash of the data is already predetermined by votes.

There is a possibility of never staking the superblock, caused by
network not reaching vote consensus
or all nodes with the popular vote going offline.
Missing superblock is bad for the network, but it is not expected
to happen often. But in that case, a new attempt will be made next day.

The node that staked a superblock receives a block reward. Other nodes
that placed a winning vote (voted for sb that was then staked) also receive
a reward, but later, in a coinstake transaction. The amount of both rewards
should be wisely chosen or even can be made calculated from difficulty etc.
