# Quick Tutorials

## FileMaintenance.ps1

### Preparation
Place FileMaintenance.ps1 and CommonFunctions.ps1 in a same folder that you want. 

Execute 'kickme_first.bat' with administrator privilege, and new event source 'Infra' is registered in Windows EventLog.

PowerShell 5.0 or later is required. If you run the scripts on the Windows Server 2008 , 2008R2 , 2012 ,2012R2 , install WMF(Windows Management Framework)5.0 or later. 

https://docs.microsoft.com/ja-jp/powershell/scripting/install/installing-windows-powershell?view=powershell-7#upgrading-existing-windows-powershell
  
### Quick Start
At first execute and select dummy folder for tutorials, you will get a list of files in the folder.  

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -verbose
```

Learn how to use -Action option. 

At first you should specify -WhatIf option.
With -WhatIf option you can test option's usage safely.  
With -WhatIf option all actions such as Delete or Copy etc, will be 'WhatIf' in the log.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Copy -MoveToFolder .\OldLogs  -WhatIf  
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -WhatIf
```

If you confirm all actions , remove -WhatIf option.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete
```

Next, learn how to find files in the folders.
-Days and -RegularExpression options are useful criteria.    

-Days option find files which match number of days elapsed.  
-RegularExpression option select files which match Regular Expression. In the sample it means "files ends with .txt extionsion" 

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -Days 3 -RegularExpression '\.txt$'
```

Try complex action with two action options -PreAction and -Action.  
This sample has 2 actions.  

-PreAction option manages file to compress or archive or add time stamp to filename.
With -PreAction option , 'alert.log' is compressed and added time stamp. New File like 'alert_YYYYMMDD_HHMMSS.log.zip' is created and placed in -MoveToFolder 'D:\OLD'  
Only -PreAction option accepts multiple arguments , such as 'Compress,AddTimeStamp' , 'AddTimeStamp,MoveNewFile' 
 
-Action option makes original 'alert.log' to clear null.

If middleware output log in same filename continuously , use this combined actions.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -PreAction AddTimeStamp,Compress,MoveNewFile -MoveToFolder D:\OLD -Action NullClear -RegularExpression '^alert\.log$'
```

FileMaintenance.ps1 has 3 action sections (-PreAction , -Action , -PostAction)
And you can make complex file management. 

## Wrapper.ps1
If you make FileMaintenance.ps1 to process multiple folders, use Wrapper.ps1.

At first, you make a command file 'command.txt' with an editor software.
Write commands in the command file, and save it.
Execute Wrapper.ps1 with specification command path and command file, you can manage multiple folders.

```

command.txt
-TargetFolder D:\TEST -Action Delete -Days 3 -RegularExpression '\.txt$'
-TargetFolder D:\TEST -PreAction AddTimeStamp,Compress,MoveNewFile -MoveToFolder D:\OLD -Action NullClear -RegularExpression '^alert\.log$'

PS D:\Wrapper.ps1 -CommandPath .\FileMaintenace.ps1 -CommandFile .\command.txt
```
 