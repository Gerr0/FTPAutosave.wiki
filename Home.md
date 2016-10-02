# Welcome to the FTPAutosave wiki!

Program copies files in FTP servers such as Robot controllers, and zips the copied files to a single file.

Program requires a device list in the same folder as the program.

Default list name is: [ FTPAutosave.csv ]

Format for each device is: Device_Name,Device_IP,user,password,#

e.g. Robot1,138.186.8.1,FtpUsername,FtpPassword,# 


The name of the list will be the name assigned to the completed backup name plus the date/time stamp.

Available arguments:

[ /? ] to display help.

[ /show ] to pause at the end of program.

[ /nolog ] to not include a log in backups.

[ /debug ] to display debug steps.

[ /nodown ] to skip download calls.

[ /csv ] to use a diffent device list. e.g. FTPAutosave.bat /csv FileNameWithoutExtension

Dates are in mm/dd/yyyy format.