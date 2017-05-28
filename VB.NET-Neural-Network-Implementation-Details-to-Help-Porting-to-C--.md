## Introduction
This is a work in progress document to help prepare us for porting the NN code into C++. The document will contain implementation details of the current VB.NET code, info of file formats and suggested improvements.

## Current Implementation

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