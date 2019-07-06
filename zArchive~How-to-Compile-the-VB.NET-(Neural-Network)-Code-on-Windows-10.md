This short tutorial explains how to compile the Neural Network code on a Windows 10 machines. In order to proceed you will need to install Visual Studio but the free version will work. You also need an existing installation of Gridcoin to copy some dll files. 

## Step 1: Download and Install Visual Studio Community

Head over to the [Visual Studio download page](https://www.visualstudio.com/downloads/) and download the latest version of Visual Studio Community edition.

Run the Visual Studio Community Installer and Click the Option to install Visual Studio Community 2017. Tick the .NET desktop development option when installing.

## Step 2: Clone the Git Repository and Prepare Environment

Clone the repository and then create a new folder called **release** inside the Gridcoin-Research folder. Now copy the following files into the release folder from your GridcoinResearch installation folder.

- GRCSec.dll
- icsharpcode.sharpziplib.dll
- openpopstake.dll
- sqlitestake.net.dll

The files above are dependencies required by the VB.NET project to build.

## Step 3: Open Solution

1. Launch Visual Studio 2017 as an Administrator
2. Click Open Project / Solution
3. Navigate to `Gridcoin-Research\contrib\Installer\GridcoinResearch.sln` and open it.

*Note: When opening the solution you might be asked to download .NET framework 3.5/4 or change the target framework. Keep the target framework as it is by downloading the older .NET Framework.*

## Step 4: Build the Project
To build the project Right Click on the **boincstake** project and then click **Build**.

The output will be copied to the **release** folder as the following files:

- BoincStake.dll
- BoincStake.pdb (If Debug was selected on Build)
- BoincStake.tlb
- BoincStake.xml

You can now copy these files to the GridcoinResearch installation folder overwriting the existing ones.