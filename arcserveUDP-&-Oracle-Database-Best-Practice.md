arcserveUDP & Oracle Database Best Practice

With job scheduler in arcserveUDP , use these scripts

Before backup
pre_arcserve.bat

After Snap shot
post_arcserve.bat

after backup
end_arcserve.bat

With job scheduler such as JP1 AJS , Systemwalker , use these scripts

Before backup
none

After Snap shot
end_snapshot.bat

after backup
end_arcserve.bat

Sample file path
```
D:\Scripts\Infra\pre_arcserve.bat
D:\Scripts\Infra\post_arcserve.bat
D:\Scripts\Infra\end_arcserve.bat
D:\Scripts\Infra\end_snapshot.bat
D:\Scripts\Infra\FileMaintenance.ps1
D:\Scripts\Infra\CommonFunctions.ps1
D:\Scripts\Infra\CheckFlag.ps1
D:\Scripts\Infra\OracleDB2NormalMode.ps1
D:\Scripts\Infra\OracleDB2BackUpMode.ps1
D:\Scripts\Infra\StartService.ps1
D:\Scripts\Infra\Wrapper.ps1
D:\Scripts\Infra\LoopWrapper.ps1
D:\Scripts\Infra\lock\BkupDB.flg
D:\Scripts\Infra\lock\EndSnapshot.flg
D:\Scripts\Infra\SQL\SQLs.ps1
D:\Scripts\Infra\SQL\DeleteArchivelog.rman
D:\Scripts\Infra\Logs\SQL.log
D:\Scripts\Infra\Logs\RMAN.log
```