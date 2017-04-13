On this page I would like to collect, what does the Neural Network do. Please contribute if you can.

The NN plays important role in research reward distribution. It runs only on Windows nodes. Source code is not available to my knowledge.

Is it really a [Neural Network](http://en.wikipedia.org/wiki/Artificial_neural_network)? What type? Should the name be changed to prevent confusion?

## Overview

Nodes running the NN periodically download exported statistics from boinc servers. This data is then serialized into some unknown format and hashed. The hash is published to network as NeuralHash. Based on numbers of nodes publishing a given neural hash, the network selects one as the popular neural hash. Every day, then neural network data is included into the superblock. Other nodes check whether the data in the pending match the popular neural hash and only then accept the superblock.

## Data sources

todo

Example: <https://www.worldcommunitygrid.org/boinc/stats/>

## Serialization format.

todo

## Improvements

## Scalability Consideratios

- dropping the team requirement

## Porting to Linux

Preferably rewrite to C++.

