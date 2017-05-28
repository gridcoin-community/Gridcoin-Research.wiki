## Introduction
This is a work in progress document to help prepare us for porting the NN code into C++. The document will contain implementation details of the current VB.NET code, info of file formats and suggested improvements.

## How the C++ Communicates with .NET

The sync process is kicked off by one of the following:

- Running the `execute sync dpor2` command at the console. 
- A timer in **main.cpp** runs every 45,000 seconds. `Timer("SyncNeuralNetwork", 500)`
- There's also another process in **main.cpp** that runs every 2700 seconds but only when the time since the last superblock is greater than 20 hours.

All of the above conditions trigger a sync by executing the `FullSyncWithDPORNodes` function.

The `FullSyncWithDPORNodes` function inside **main.cpp** is called which only runs on Windows with wallets that have the QT GUI (`#if defined(WIN32) && defined(QT_GUI)`).

The function generates the following data structure and then passes it to the VB.NET 

```xml
<WHITELIST>sWhitelist</WHITELIST>
  <CPIDDATA>
	cpiddata
  </CPIDDATA>
  <QUORUMDATA>
    <AGE>sAge</AGE>
    <HASH>consensus_hash</HASH>
    <BLOCKNUMBER>sBlock</BLOCKNUMBER>
    <TIMESTAMP>sTimestamp</TIMESTAMP>
    <PRIMARYCPID>msPrimaryCPID</PRIMARYCPID>
  </QUORUMDATA>
```

*Note: still need to fill in the missing data (in the variables) of the data structure above.*

Once the data structure is created the `qtExecuteGenericFunction` is called which calls the `SetTestNetFlag(string sData)` .NET function via COM. The value passed to `SetTestNetFlag` is either **TESTNET** or **MAINNET**.

With the network set, the C++ function `qtSyncWithDPORNodes` is called (located in bitcoingui.cpp). This function calls the `SyncCPIDsWithDPORNodes(string sData)` .NET function via COM.

*Note: the string data passed via COM are is converted into a QString.*

## Current VB.NET Implementation

The `execute syncdpor2` command kicks of a full syncronization by calling the `CompleteSync` function inside the `modPersistedDataSystem.vb` file.

Here is a high level overview of the steps that happen in the `CompleteSync` function (further details will follow):

1. Check to see if the sync can run. (TODO: Find out time interval since last sync requirements)
2. If can sync then call `EnsureNNDirExists` this function checks to see if the **NeuralNetwork** folder exists. If not it creates it.
3. Call `EnsureTeamIsSynchronized`. 
4. Call `UpdateMagnitudesPhase1`.
5. Call  `UpdateMagnitudes`.
6. If the **exportmagnitude** config option is enabled then `ExportToCSV2` is called which creates a CSV file.
7. Finally the LastSync time is set and then the `StoreHistoricalMagnitude` function is called which logs magnitueds for charting.

## Further Details
TODO: List in detail what happens in each function.


## File Formats
TODO: Explain the format of specification of each file in the NeuralNetwork folder.

## Suggested Improvements
TODO: Recommended improvements. Stoe data in sqlite etc. 