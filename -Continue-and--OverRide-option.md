You can control copy and move action when files exist in the destination.

##### Specify no option.

If a file exist in the destination, the script output an Error and terminate and return Error exit code.

##### OverRide

The script override files in the destination.
If a file in the destination is equal or newer than last write time of the source file, the script output a Warning and return Warning exit code.

##### Continue

The script dose not override files in the destination and skip processing the source file and process next files.

##### AsNormal

If files exist in the destination, with -Continue or -OverRide option the script output a Warning and return Warning exit code.

With AsNormal, the script return Normal exit code.

If you want to specify 'AsNormal' , specify -ContinueAsNormal or -OverRideAsNormal option.

##### OverRideForce

The script override files in the destination.
Evenif a file in the destination is equal or newer than last write time of the source file, the script dose not output a Warning and return Normal exit code.

#### Reminds

-OverRide(AsNormal,Force) is prior to -Continue(AsNormal)

But -OverRide(AsNormal,Force)'s priority is only for local action.
Without -Continue option, if the script fails to process in another section or another reason (e.g. an execution user of the script dose not have a write permission of the destination file) , the script terminates.
With -Continue option, if the script fails, dose not terminate and process continuously.