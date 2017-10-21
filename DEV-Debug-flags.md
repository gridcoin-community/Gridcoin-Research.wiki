There are multiple debug flags that enable various debugging messages.

Command line | program variable | notes
------------- | ---------------- | ------------
-debug=true   |  fDebug     | Basic client messages
-debugnet=1   |  fDebugNet  | GetBlocks messages; Enabled by default with debug=true
-debug2=true  |  fDebug2    | Staking messages; Node corruption messages
-debug3=true  |  fDebug3    | Block, GetBlocks, Research, Neural, Admin/Network messages
-debug10=true |  fDebug10   | Beacon, Thread, Modifier, Neural, CheckBlock, Research, Peer, Miner, Network 


TODO reorganize the debug messages according to proper categories. (iFoggz I'll do this at some point)