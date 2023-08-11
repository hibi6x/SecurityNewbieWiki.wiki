
`export iptr=[ip target]`   
`nmap -sT -A -p- -T4 -v $iptr` - TCP connect scan  
`nmap -A -p- -T4 -v $iptr -oN nmap-$iptr.out` - Syn scan  
`nmap --script=mysql-enum -v $iptr -oN nmap-mysql-$iptr.out` - activating LUA scripts in this case list mysql users