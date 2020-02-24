# arcserveUDP & Oracle Database Best Practice

## With job scheduler in arcserveUDP , use these scripts

|arcserve setting|script|
|----|----|
|Before backup|pre_arcserve.bat|
|After Snap shot|post_arcserve.bat|
|after backup|end_arcserve.bat|

## With job scheduler such as JP1 AJS , Systemwalker , use these scripts

|arcserve setting|script|
|----|----|
|Before backup|none|
|After Snap shot|end_snapshot.bat|
|after backup|end_arcserve.bat|

Sample file path
```
D:\Scripts\Infra\shell\ps1 and bat files

D:\Scripts\Infra\lock\Flag files

D:\Scripts\Infra\config\command.txt and loopwrapper.txt

D:\Scripts\Infra\SQL\SQLs.ps1 and DeleteArchivelog.rman

D:\Scripts\Infra\Logs\SQL.log and RMAN.log
D:\Scripts\Infra\Bk_Logs\old log file
```