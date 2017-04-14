On this page I would like to collect, what does the Neural Network do. Please contribute if you can.

The NN plays important role in research reward distribution. It runs only on Windows nodes. Source code is not available to my knowledge.

Is it really a [Neural Network](http://en.wikipedia.org/wiki/Artificial_neural_network)? What type? Should the name be changed to prevent confusion?

## Overview

Nodes running the NN periodically download exported statistics from boinc servers. This data is then serialized into some unknown format and hashed. The hash is published to network as NeuralHash. Based on numbers of nodes publishing a given neural hash, the network selects one as the popular neural hash. Every day, then neural network data is included into the superblock. Other nodes check whether the data in the pending match the popular neural hash and only then accept the superblock.

First you send a beacon and then you wait to be included into NN. (verify)

## Data sources

The block-chain: Project beacons and user beacons are loaded from the block-chain. User beacons last for 6 months. Project beacons are issued and signed by Rob (who else?). Previous superblock data?

Individual project exported stats: Downloaded as gzipped XML file from the project web via HTTP or HTTPS.
Due to large size of the xml NN syncing is quite slow.

Project (url) | compressed | uncompressed | user count
------------- | ---------- | ------------ | ----- 
[SETI](http://setiathome.berkeley.edu/stats/) | 105MiB | 499MiB | 1.6Mi
[WCG](https://www.worldcommunitygrid.org/boinc/stats/) | 34MiB | 155MiB | 511ki

## Serialization format.

todo

## Improvements

- Vulnerability to Sybil attack?
- avoid downloading team.gz
- reduce load on the servers
- calculate magnitude from difference in total credit
  - exported stats RAC might be old

## Scalability Consideratios

- dropping the team requirement
- [#121](../issues/121)
- [#212](../issues/212)

### proposal

Put an integer d in superblock. All nodes whose d bits of hash of public key matches d bits of hash of the superblock download the stats from projects. Then node shares this data, signed with it's own key, with the network. Eventually NN nodes reach a consensus on what data is correct and someone puts it into next superblock along with information how many nodes provided correct and incorrect data and new d value. Value of d is modified so just enough nodes download the stats data.

Nodes choose their key-pairs by random then hash of public key is (practically) uniform value. Matching first d bits (or last, doesn't matter) selects a random subset from all the nodes. We can apply additional restrictions (minimal weight/magnitude). The average size of this selected subset is n*2^-d (where n is count of online nodes passing restrictions).

If the superblock hash is somehow biased (like in PoW coins, begins with zeros), we can use hash as prng like so: Put m0 in superblock and assign m1=hash(m0). Then use m1 as "hash of the superblock" in first paragraph. Include m1 in next superblock.

Keypair from the beacon could be reused as keypair in first paragraph with added bonus that only researchers would be allowed to provide NN data.

## Porting to Linux

Preferably rewrite to C++.

