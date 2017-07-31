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

### Proposal to RAC calculation

When a project is offline or does not update it's exported stats, NN keeps using
the old values of User and Team RAC. This results in 
free mag if the project is actually down or wrong mag if only the
stats are wrong.

I propose that NN should compute user magnitude based on difference in user
total credit. There are multiple ways to do it, (todo).

(Todo description)

For [[Tonemackay's proposal|DEV CPID Ownership#tonemackay-proposal]] on cpid ovnership the format must be changed anyway because it uses user IDs rather then CPIDs.

## Scalability Considerations

- dropping the team requirement
- each researcher takes 18 bytes in superblock
- [#121](../issues/121)
- [#212](../issues/212)

Each NN participant must download the stats data from project servers at least once per day.
This places significant load on the project servers.

### proposal

Put an integer d in superblock. All nodes whose d bits of hash of public key matches d bits of hash of the superblock download the stats from projects. Then node shares this data, signed with it's own key, with the network. Eventually NN nodes reach a consensus on what data is correct and someone puts it into next superblock along with information how many nodes provided correct and incorrect data and new d value. Value of d is modified so just enough nodes download the stats data.

Nodes choose their key-pairs by random then hash of public key is (practically) uniform value. Matching first d bits (or last, doesn't matter) selects a random subset from all the nodes. We can apply additional restrictions (minimal weight/magnitude). The average size of this selected subset is n*2^-d (where n is count of online nodes passing restrictions).

If the superblock hash is somehow biased (like in PoW coins, begins with zeros), we can use hash as prng like so: Put m0 in superblock and assign m1=hash(m0). Then use m1 as "hash of the superblock" in first paragraph. Include m1 in next superblock.

Keypair from the beacon could be reused as keypair in first paragraph with added bonus that only researchers would be allowed to provide NN data.

## Porting to Linux

Preferably rewrite to C++. Ravon opened [a Task](../issues/289) on it.

[BullShark](/3ullShark) adapted the current NN code to dotNET core, which can run on Linux.
The results are [in this repo](/3ullShark/Gridcoin-Research/tree/dotnetcore).

