# Quick Tutorials

## FileMaintenance.ps1

At first , execute and select dummy folder for tutorials.

`PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST`

You get a list of files in the folder.  

Learn how to use -Action option. With -NoAction option you can test option usage safely.  
With -NoAction option all actions such as Delete , Copy etc. would be 'Warning' in the log.

`PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -NoAction`

If you would confirm all actions , remove -NoAction option.

`PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete`

Next learn how to select files in folders.
-Days and -RegularExpression options are useful.  
-Days option select files which match number of days elapsed.  
-RegularExpression option select files which match Regular Expression. In the sample it means "files ends with .txt extionsion" 

`PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -Days 3 -RegularExpression '\.txt$'`