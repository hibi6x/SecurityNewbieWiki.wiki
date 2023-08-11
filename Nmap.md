
`export iptr=[ip target]` 
`nmap -sT -A -p- -T4 -v $iptr` - TCP connect scan
`nmap -A -p- -T4 -v $iptr -oN nmap-$iptr.out` - Syn scan