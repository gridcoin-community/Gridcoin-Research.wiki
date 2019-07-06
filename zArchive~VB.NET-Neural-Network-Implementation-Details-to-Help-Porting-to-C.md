## Introduction
This is a work in progress document to help prepare us for porting the NN code into C++. The document will contain implementation details of the current VB.NET code, info of file formats and suggested improvements.

See also [[DEV-Neural-Network]]. Merge? Btw thank you for this doc.

## How the C++ Communicates with .NET

The sync process is kicked off by one of the following:

- Running the `execute sync dpor2` command at the console. 
- A timer in **main.cpp** runs every 45,000 seconds. `Timer("SyncNeuralNetwork", 500)`
- There's also another process in **main.cpp** that runs every 2700 seconds but only when the time since the last superblock is greater than 20 hours.

All of the above conditions trigger a sync by executing the `FullSyncWithDPORNodes` function.

The `FullSyncWithDPORNodes` function inside **main.cpp** is called which only runs on Windows with wallets that have the QT GUI (`#if defined(WIN32) && defined(QT_GUI)`).

The function generates the an XML formatted data structure and then passes it as a parameter to .NET via the SyncCPIDsWithDPORNodes function. See the `sData` structure in the File Formats section below.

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

### EnsureTeamIsSynchronized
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
    
### UpdateMagnitudesPhase1
The purpose of the `UpdateMagnitudesPhase1` function is to extract the data from the `msSyncData` field and put it into suitable files that can be later processed by `UpdateMagnitudes`. 

The function also initiates a download of the project stats files for each whitelisted project. The files downloaded are: `user.xml.gz` and `team.xml.gz`.

Detail of the steps involved.

1: The existing files in the NeuralNetwork folder are removed. 
  
  - project*
  - projects*
  - whitelist*
  - cpid*

2: A function called `UpdateSuperblockAgeAndQuorumHash` is called which creates a file named **historical_magnitude_QuorumHash.dat** with the following contents:

```xml
2017/5/30/13/35/22<COL>2017/6/29/13/35/21<COL>1/1/1/0/0/0<COL>quorumhash<COL>45489<COL><COL>05-29-2017 23:53:20<COL>912552<COL><COL><COL><COL><COL>0
```

3: The whitelist is extracted into a `string` array of:

```xml
[PROJECT]<COL>[URL]
```

4: For each whitlisted project a file is created named **whitelist_whitelist_Amicable_Numbers.dat** with the following contents:

```xml
2017/5/30/13/35/32<COL>2017/6/13/13/35/31<COL>2017/5/29/13/35/31<COL>amicable_numbers<COL>http://sech.me/boinc/Amicable/@<COL><COL><COL><COL><COL><COL><COL><COL>0
```

5: The cpid data is extracted into an array and for each cpid the data is written to a cpid file with the name **cpid_cpids_002a9d6f3832d0b0028606d907e09d97.dat**. The data for the file looks like:

```xml
2017/5/30/16/5/25<COL>2017/6/13/15/56/51<COL>2017/5/29/15/56/51<COL>002a9d6f3832d0b0028606d907e09d97<COL>002a9d6f3832d0b0028606d907e09d979e9632696b396a95c938c93c37366738986a373732383c41963b9b9897c6c964637362657370767466383a41686e626a6d2f64706e<COL><COL>1a9c7e6f0244dca7796a9b658b6c491b5b42fb05af692c4131cb941124604fa4<COL>S5bApS1MTLj8AW8kzb9a7q8SbC2VpzeWGa<COL>True<COL><COL><COL><COL>0
```

6: The `DownloadGZipFiles()` function is called which loops through each whitelist project file and downloads the **user.xml.gz** and **team.xml.gz**. The compressed files are decompressed. user.xml.gz to user.xml and team.xml.gz to team.xml. The team id is searched for inside the team.xml file and then a file is generated with the name **team.master.dat** containing all the records of the users with the team id (Gridcoin). 

Once the files have been downloaded they are combined into **db.dat** with only records that are less than 32 days being included.

Finaly an error is logged if the total projects stored in the **db.dat** is less than the whitelisted projects count.

### UpdateMagnitudes
TODO: explain `UpdateMagnitudes`.

### ExportToCSV2
TODO: explain `ExportToCSV2`.

### StoreHistoricalMagnitude
TODO: explain `StoreHistoricalMagnitude`.


## In Memory File Structure Passed to .NET
The following datastructure is passed to the .NET Code to and is used by the `CompleteSync()` function to generate the magnitudes.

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

Example value of `sWhiteList`:

```xml
Amicable_Numbers<COL>http://sech.me/boinc/Amicable/@<ROW>Citizen_Science_Grid<COL>http://csgrid.org/csg/stats/@<ROW>
```

Example value of `cpiddata`:

```xml
<COL><ROW>002a9d6f3832d0b0028606d907e09d97<COL>MDAyYTlkNmYzODMyZDBiMDAyODYwNmQ5MDdlMDlkOTc5ZTk2MzI2OTZiMzk2YTk1YzkzOGM5M2MzNzM2NjczODk4NmEzNzM3MzIzODNjNDE5NjNiOWI5ODk3YzZjOTY0NjM3MzYyNjU3MzcwNzY3NDY2MzgzYTQxNjg2ZTYyNmE2ZDJmNjQ3MDZlOzFhOWM3ZTZmMDI0NGRjYTc3OTZhOWI2NThiNmM0OTFiNWI0MmZiMDVhZjY5MmM0MTMxY2I5NDExMjQ2MDRmYTQ7UzViQXBTMU1UTGo4QVc4a3piOWE3cThTYkMyVnB6ZVdHYTswNDFhZmFmMjM5NjI4ZGU2Y2JlZDgyYjM2MTNjOTRjYzE5NjdjMjlkZjNiYTIzMjk0ODI3Y2MyZjgyYWIxMWVlN2Q1ZTZiNTRiMWVlZDc3Y2QxYTU1NDk0YWRkOGY1YmY3NDI3NmRjMzE0YjM5NDg0YzVhYmNkYzQ3NTYwMmVlNTA2<ROW>004167638daf46847501be39de7e941b<COL>
```

The first `<ROW>` contains testnet data. (TODO: determine what the data is)
Remaining rows contain CPID data split into an array using `<COL>`.

```
[0] = CPID
[1] = Base64 of CPID data delimited by ;

// array of decoded Base64 data
[0] = CPIDv2
[1] = BlockHash (what is this?)
[2] = Address
[3] = Beacon public key (Not sure 041afaf239628de6cbed82b3613c94cc1967c29df3ba23294827cc2f82ab11ee7d5e6b54b1eed77cd1a55494add8f5bf74276dc314b39484c5abcdc475602ee506)
```


## Files and Structure Details

### historical_magnitude_QuorumHash.dat
Example structure:
```xml
2017/5/30/13/35/22<COL>2017/6/29/13/35/21<COL>1/1/1/0/0/0<COL>quorumhash<COL>45489<COL><COL>05-29-2017 23:53:20<COL>912552<COL><COL><COL><COL><COL>0
```
TODO: Explain fields

### whitelist_whitelist_Amicable_Numbers.dat
Example structure:

```xml
2017/5/30/13/35/32<COL>2017/6/13/13/35/31<COL>2017/5/29/13/35/31<COL>amicable_numbers<COL>http://sech.me/boinc/Amicable/@<COL><COL><COL><COL><COL><COL><COL><COL>0
```
TODO: Explain fields.

### cpid_cpids_4c0eb661ed67994e9229e785dc5312ec.dat
Example structure:
```xml
2017/5/30/16/5/25<COL>2017/6/13/15/56/51<COL>2017/5/29/15/56/51<COL>002a9d6f3832d0b0028606d907e09d97<COL>002a9d6f3832d0b0028606d907e09d979e9632696b396a95c938c93c37366738986a373732383c41963b9b9897c6c964637362657370767466383a41686e626a6d2f64706e<COL><COL>1a9c7e6f0244dca7796a9b658b6c491b5b42fb05af692c4131cb941124604fa4<COL>S5bApS1MTLj8AW8kzb9a7q8SbC2VpzeWGa<COL>True<COL><COL><COL><COL>0
```
TODO: Explain fields

### team.master.dat
The **team.master.dat** contains a list of records for each user in the Gridcoin team.

```xml
<user> 
  <id>2960</id> 
  <name>bendenn</name> 
  <country>None</country> 
  <create_time>1495183833</create_time> 
  <total_credit>2613124.891831</total_credit> 
  <expavg_credit>164124.201934</expavg_credit> 
  <expavg_time>1496153019.947168</expavg_time> 
  <cpid>baa2eefa36081bc3e8b9b8b90ee20d8c</cpid> 
  <teamid>1806</teamid>
</user>
```

### db.dat
The **db.dat** contains a list of all combined master.dat records in the following format:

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