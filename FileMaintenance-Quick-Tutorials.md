# Quick Tutorials

## FileMaintenance.ps1

At first , execute and select dummy folder for tutorials.

`PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST`

You get a list of files in the folder.  

Learn how to use -Action option. But with -NoAction option , you can test option usage.
With -NoAction option all actions such as Delete , Copy etc. would be 'Warning'

`PS D:\FileMaintenace> .\FileMaintenance.ps1 -TargetFolder D:\TEST -Action Delete -NoAction`