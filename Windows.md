## File system
The file system used in modern versions of Windows is the New Technology File System or simply **NTFS**  
Older file systems is FAT16/FAT32 still used in USB drives  
NTFS functionalities are:  
* Supports files larger than 4GB  
* Set specific permissions on folders and files  
* Folder and file compression  
* Encryption  
There is special functionality in NTFS called ADS (alternative data stream)  

## Windows/System32 folders
 C:\Windows is where basically windows OS is installed and where environment variables sit.  
C:\Windows\System32 keeps critical files for operating system, if something will be changed or deleted it can cause unstable or non operational OS.  

## User Accounts
Typical Windows installation will have Administrator and Standard user. Administrator can make changes to OS such as adding/deleting users, install programs, modify configuration of systems while Standard User can only make changes to folders/files which belong to user in his home directory, can't install programs or do the changes to OS. Each time new user is created at the first login system will create profile of the user under C:\users\profilename. Another way to manage users is through snap-in called Local User and Group Management. It can be run via `lusrmgr.msc`

