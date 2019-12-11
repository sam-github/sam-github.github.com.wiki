# Windows

https://cmder.net/

## Cleaning up temorary files

Open up regedit.exe through the Start Menu search or run box, and then browse
down to the following key:

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\VolumeCaches\Temporary
Files`

Once you’re there, you’ll see the LastAccess value on the right-hand side, which
contains a value that specifies the number of days, which you can change to
whatever you’d like.
