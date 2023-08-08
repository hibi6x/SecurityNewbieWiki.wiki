# Telnet

### Command
``Telnet [ip] [port]``  

After connecting to telnet you can run command with .RUN. Example with ping from remote host:  

``.RUN ping [IP]``

### What is reverse shell ?  
In in the internet world you are protected by various security mechanism like firewall, ips/ids. However these mechanism protect you with incoming traffic.
In the reverse shell it is kind of technique of acquiring access to the target machine shell and execution via establishing connection with attacker machine. The attacking machine has a listening port, on which it receives the connection, resulting in code or command execution being achieved  

### TCPDUMP
The attacking machine has a listening port, on which it receives the connection, resulting in code or command execution being achieved. Example:  
`sudo tcpdump ip proto \\icmp -i [interface name]`
