`nmap -sT -A -T4 -sV -v -p- $ip` - TCP connect scan

`export iptr=[ip target]`  
`nmap -A -p- -v $iptr -oN nmap-$iptr.out` - Syn scan