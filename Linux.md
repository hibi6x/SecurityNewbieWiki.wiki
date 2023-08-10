# Linux permissions  

r (read) has value of 4  
w (write) has valua of 2  
x (execute) has a value of 1  

file permission with `rw-` has value of 6 and `rwx` has value of 7  
Newly created file has default value `rw-r--r--` which translates into 644, this means that file owner can read/write and all others can only read  
Permission consist of 3 triplets, first triplet is permission for owner, second for group and third for others  
* the file create has read and write permission **`-rw-`**`r--r--`  
* the file's group creator has read permission `-rw-`**`r--`**`r--`  
* others have read permissions represented by the triplet `-rw-r--`**`r--`**  

Default permission on directory is 755 which translates to `drwxr-xr-x` 
Default permission for file is 644 which translates to `-rw-r--r--` 

Changing permission on the file through `chmod` function. Below example:  
`chmod 744 <file-name>`  `-rwxr--r--`  
Similar with symbolic approach would be `chmod u+rwx,go+r `-rwxr--r--` where `+` represents add permission and `-` remove permission

## Special permission  
**SUID** which represents special UID gives the user special permission access. A file with **SUID** set always execute as user who owns the file regardless of the user who is passing the command. In the example below is the user will run command it will do it with root permission
![image](https://github.com/hibi6x/SecurityNewbieWiki/assets/35140386/c28439d8-7f01-4620-b7ea-6bd34fdaf6af)  
**SGID**  
* If set on a file, it allows the file to be executed as the group that owns the file 
* If set on a directory, any files created in the directory will have their group ownership set to that of the directory owner  
example `drwxrws---` 
 
**Sticky bit**  
This permission restrict file deletion inside directory if set on directory level. Only owner can delete. Common example is /tmp directory  
![image](https://github.com/hibi6x/SecurityNewbieWiki/assets/35140386/c9184ce4-4f03-4036-a911-0795f96c235a)

Special permission are set with `chmod X### <file or directory>  
under X there are following settings  
* Start at 0  
* SUID = 4  
* SGID = 2  
* Sticky = 1  

