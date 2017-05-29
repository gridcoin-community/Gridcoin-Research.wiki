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

*Note: the string data passed via COM is converted into a QString.*

## Current VB.NET Implementation

The entry point that starts the sync process in .NET is the `SyncCPIDsWithDPORNodes` function located in **Utilization.vb**. The data passed to this function from C++ is stored in a private field called `msSyncData` and then `SyncDPOR2` is called (**located in modPersistedDataSystem.vb**).

`SyncDPOR2` checks to see if the sync can run. It does this by checking the following conditions:

- If the time difference since last sync is > 10 minutes then sync
- Only sync if the **disableneuralnetwork** config option is `false`.

If the conditions above are met then the `CompleteSync` function is run on a new thread.

Here is a high level overview of the steps that happen in the `CompleteSync` function (further details will follow):

1. Check to see if the sync can run (does the same time check again).
2. If can sync then call `EnsureNNDirExists` this function checks to see if the **NeuralNetwork** folder exists. If not it creates it.
3. Call `EnsureTeamIsSynchronized`.
4. Call `UpdateMagnitudesPhase1`.
5. Call  `UpdateMagnitudes`.
6. If the **exportmagnitude** config option is enabled then `ExportToCSV2` is called which creates a CSV file.
7. Finally the LastSync time is set and then the `StoreHistoricalMagnitude` function is called which logs magnitueds for charting.

## Further Details

## EnsureTeamIsSynchronized
The purpose of the `EnsureTeamIsSynchronized` function is to decide if the project data should be deleted from the **NeuralNetwork** folder or not. It does this by extracting the `double` located in `<QUORUMDATA><AGE>` and then checking the following conditions match.

```
const SYNC_THRESHHOLD = 60 * 24; // 24 hours
double dWindow = 60 * 60; // 1 hour before and 1 hour after superblock expires
if (dAge > 86400 - dWindow) && < (86400 + dWindow) {
    double lAgeOfMaster = GetUnixFileAge("NeuralNetwork\db.dat");
    if (lAgeOfMaster > SYNC_THRESHHOLD) {
        // delete the following project files
        
        // db.dat
        // *.gz
        // *master.dat
        // *team.xml
        // *team.gz
    }
}
```
    
## UpdateMagnitudesPhase1
### Highlevel
The UpdateMagnitudesPhase1 Function first extracts the fields from the generated xml into variables of their subsequent data types. It then calls 'UpdateSuperblockAgeAndQuorumHash'
Afterwards it splits the whitelist into its components, first extracting its rows, then its columns. Each individual data field is then added as a new entry into a data structure. For each row processed, a time stamp of when it will expire 14 days? in the future and when it was synced is added. This data structure is then stored in the data warehouse with a call to store(). 
The process of parsing the entry into a data structure is then repeated for the CPID. Again an expiry and sync date is added and it is stored in the data warehouse. 
Afterwards it calls the 'DownloadGZipFiles' sub of the 'clsBoincProjectDownload' module. 

## UpdateMagnitudes
TODO: explain `UpdateMagnitudes`.

## ExportToCSV2
TODO: explain `ExportToCSV2`.

## StoreHistoricalMagnitude
TODO: explain `StoreHistoricalMagnitude`.

## File Formats

**db.dat** contains a list of records in the following format:

```xml
<project>
  <name>amicable numbers</name>
  <team_name>gridcoin</team_name> 
  <id>41</id> 
  <username>arsen.salamakha</username> 
  <country>Ukraine</country> 
  <create_time>1485239383</create_time> 
  <total_credit>5523968.037592</total_credit> 
  <expavg_credit>130322.766114</expavg_credit> 
  <expavg_time>1495584518.746753</expavg_time> 
  <cpid>a2e48b7a0466a6166dab13ec6ca1bff5</cpid> 
  <teamid>1806</teamid> 
  <has_profile/>
</project>
```

TODO: Explain the rest of files in the NeuralNetwork folder.

## Suggested Improvements
- Don't run both timer processes in **main.cpp** as could cause a race condition. 
- Only download the project stats file when the Last-Modified Content header is different to the one that was last downloaded. e.g. `curl -sI https://download.worldcommunitygrid.org/boinc/stats/user.xml.gz 2>&1 | grep 'Last-Modified:'`
- Store the downloaded and computed magnitudes in a sqlite database and use paging in the new UI to make loading data quicker and use less memory.

TODO: Add more improvements.