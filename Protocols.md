# HTTP  
Stands for HyperText Transfer Protocol (S) secure  
## URL  
Helps to tell HTTP server how and what user wants to access. The URL is build in the following way: 
HTTPS://user:password@ackme.com:443/view-room?id=1#task5  
**HTTPS** - this is Schemed and say which protoc0l is used to to access the resource, it could be http, https or ftp  
**user:password** - this is used since some services will require authentication  
**ackme.com** - this is domain which translate with dns to IP  
**443** - this is just simple port  
**view-room** - this is the path of the filename or location you are trying to access  
**?id=1** - this is query string which tells the server e.g. that you wish to access page with id nr 1  
**task5** - this is exact reference to location on the page requested especially useful with long content
## Request  
the simplest request to the website can be `GET /HTTP/1.1` however usually there is more information passed to the website. 
Example request  
`GET / HTTP/1.1` - there is GET method to request home page with "/" and says to webserver which version or http we are using in this case 1.1  
`Host: ackme.com` - this says to http server we are trying to access website ackme.com  
`user-agent: Mozilla/5.0 Firefox/87.0` - we are saying which version of browser we are using    
`Referer: https://ackme.com/` - we are saying to server that website which is refering to this request is https:/ackme.com/  