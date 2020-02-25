# Quick Tutorials

## FileMaintenance.ps1

### Preparation
Place FileMaintenance.ps1 and CommonFunctions.ps1 in same folder. 
Powershell 5.0 or later is required. If you would run the scripts on the Windows Server 2008 , 2008R2 , 2012 ,2012R2 , install WMF(Windows Management Framework)5.0 or later. 

https://docs.microsoft.com/ja-jp/powershell/scripting/install/installing-windows-powershell?view=powershell-7#upgrading-existing-windows-powershell
  
### Quick Start
At first , execute and select dummy folder for tutorials.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST
```

You get a list of files in the folder.  

Learn how to use -Action option. With -NoAction option you can test option usage safely.  
With -NoAction option all actions such as Delete , Copy etc. would be 'Warning' in the log.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Copy -MoveToFolder .\OldLogs  -NoAction    
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -NoAction
```

If you would confirm all actions , remove -NoAction option.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete
```

Next learn how to select files in folders.
-Days and -RegularExpression options are useful.  
-Days option select files which match number of days elapsed.  
-RegularExpression option select files which match Regular Expression. In the sample it means "files ends with .txt extionsion" 

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -Days 3 -RegularExpression '\.txt$'
```

Try complex action with two action options -PreAction and -Action.  
-PreAction option manage file to compress or archive or add time stamp to filename.
This sample have 2 actions.  
At -PreAction option , 'alert.log' is compressed and added time stamp. New File like 'alert_YYYYMMDD_HHMMSS.log.zip' is created and placed in 'D:\OLD'  
Only -PreAction option accept multi arguments , such as 'Compress,AddTimeStamp' , 'AddTimeStamp,MoveNewFile'  
At -Action option , original 'alert.log' is null cleared.

IF middleware output log in same filename continuously , use this combined actions.

```
PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -PreAction AddTimeStamp,Compress,MoveNewFile -MoveToFolder D:\OLD -Action NullClear -RegularExpression '^alert\.log$'
```

FileMaintenance.ps1 has 3 action sections (-PreAction , -Action , -PostAction)
And you can make complex file management. 

## Wrapper.ps1
If you would make FileMaintenance.ps1 to execute many times , use Wrapper.ps1.

 
