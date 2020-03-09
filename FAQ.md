### Although I can start ChangeIISstate.ps1 on powershell and ISE window, I can not with Hitachi JP1 Automatic Job Scheduler.
#### Background
Powershell includes both 64bit(x64) and 32bit(x86) application. But Hitachi JP1 AJS is a 32bit(x86) application.  
Therefore you start ChangeIISstate.ps1 from Hitachi JP1 AJS, ChangeIISstate.ps1 runs on 32bit.  
IIS(Internet Information Server) is a 64bit application, and you can not use cmdlet such as Get-WebSeite on 32bit powershell.

#### Solution
Start 64bit powershell from 32bit application explicitly.  
Start powershell with path [C:\Windows\Sysnative\WindowsPowerShell\v1.0\powershell.exe] instead of [powershell.exe]  
On a JP1 AJS job definition , set  
[実行ファイル名(Execute Application):C:\Windows\Sysnative\WindowsPowerShell\v1.0\powershell.exe] ,  
[パラメータ(Parameter):-Command ".\ChangeIISstate.ps1 -Site SSL -TargetState Running ;exit $LASTEXITCODE" 2>&1] ,  
[ワークパス(current directory):D:\Infra\Scripts\shell]

![JP1 AJS](https://github.com/7k2mpa/FileMaintenace/wiki/images/ZUZ07211.GIF)

