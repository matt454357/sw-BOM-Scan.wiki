# Getting Started

## For Beginners

This is a C-Sharp project.  It must be compiled into an executable file.  This is a standalone program, and therefore does not require installation.

This is not a SolidWorks macro.  It runs separately, but does require that SolidWorks is installed.

Once compiled, just run the executable by double clicking on the compiled .exe file.  Make sure to keep the library files (.dll files) with the .exe file.

Depending on how you have configured Visual Studio, the executable can usually be found here:

`...\sw-BOM-Scan\bin\Release\sw_BOM_Scan.exe`

The following library files must also be present:
- SolidWorks.Interop.sldworks.dll
- SolidWorks.Interop.swcommands.dll
- SolidWorks.Interop.swconst.dll
- System.Data.SQLite.dll

The SolidWorks libraries are copied from the SolidWorks installation directory.  You should copy these DLL files from your installation because they must match the installed SolidWorks version.

The SQLite library comes from NuGet packages.

# Usage

Run sw-BOM-Scan by double clicking on the .exe file.

![image](https://user-images.githubusercontent.com/7604932/193616038-07d00061-5fe4-431c-ab06-94c5a2f841ff.png)

With SolidWorks running, and with an assembly file active, click the Refresh button.  The name of the assembly file should appear in the Active Doc box.

Click the Set Target button, and specify a name for the SQLite file.

Click the Scan button, and wait for Scan Status to reach "Scanning Completed Successfully."

![image](https://user-images.githubusercontent.com/7604932/193619054-379e1964-f43c-4984-83d2-09f7f5222cfa.png)

Finally, get a SQLite browser, open the SQLite file, and do something useful with it.
