# arcserveUDP & Oracle Database Best Practice

### With job scheduler in arcserveUDP

![arcserveUDP setting](https://github.com/7k2mpa/FileMaintenace/wiki/images/20200225_2.PNG)

|arcserve setting|script|
|----|----|
|Run a command before a backup is started|pre_arcserve.bat|
|Run a command after a snapshot is taken|post_arcserve.bat|
|Run a command after a backup is completed|end_arcserve.bat|

And mark [Run a command even when the job fails]

### With job scheduler such as JP1 AJS , Systemwalker

![JP1 Job](https://github.com/7k2mpa/FileMaintenace/wiki/images/20200225_1.PNG)

![arcserveUDP setting](https://github.com/7k2mpa/FileMaintenace/wiki/images/20200225_3.PNG)

|Event|JobScheduler Setting|arcserve setting|arcserve exec script|
|----|----|----|----|
|Check BackUpDB.flg<br>make BkupDB.flg|CheckFlag.ps1|none|none|
|Change To BackUp Mode|OracleDB2BackUpMode.ps1|none|none|
|[arcserveUDP]Start arcserveUDP_BackUp|arcserveUDPBackUp.ps1|none|none|
|[arcserveUDP]|none|Run a command before a backup is started|none|
|[arcserveUDP]finish snapshot<BR>make end_snapshot.flg|none|Run a command after a snapshot is taken|end_snapshot.bat|
|Waiting for finishing VMwareSnapshot(existing end_snapshot.flg)|Waiting for end_snapshot.flg existing|none|
|Change To Normal Mode|OracleDB2NormalMode.ps1|none|none|
|Delete archive log|OracleDeleteArchive.log|none|none|
|Delete Old Log|FileMaintenance.ps1|none|none|
|[arcserveUDP]End arcserveUDP<BR>finish arcserveUDP<BR>Delete BackupDB.flg&end_snapshot.flg|none|Run a command after a backup is completed|end_arcserve.bat|
|[crash the backup job and remain .flg files]Waiting for .flg Deleted|Waiting for end_snapshot.flg is deleted in planed elapsed time|none|none|
|[Recovery]Change To Normal Mode|OracleDB2NormalMode.ps1|none|none|
|[Recovery]Delete BackupDB.flg&end_snapshot.flg|end_arcserve.bat|none|none|

And mark [Run a command even when the job fails]

### Sample file path
```
D:\Scripts\Infra\shell\ps1 and bat files

D:\Scripts\Infra\lock\Flag files

D:\Scripts\Infra\config\command.txt and loopwrapper.txt

D:\Scripts\Infra\SQL\SQLs.ps1 and DeleteArchivelog.rman

D:\Scripts\Infra\Logs\SQL.log and RMAN.log
D:\Scripts\Infra\Bk_Logs\old log file
```