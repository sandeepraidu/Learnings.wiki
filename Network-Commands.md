### Ports listening in a domain:
    CMD>netstat -an |find /i "listening"

### check connection using port and ip ( install telnet from windows- Google how to install telnet) 
    telnet> open ip port


### check connection using ip
    cmd> ping ip 

### Steps to kill process running on port 8080 in Windows,
    netstat -ano | findstr < Port Number >
    taskkill /F /PID < Process Id >


### DNS	
    Domain name Server 	
### A record		
    A record is the Main DNS Record- has the Address  Domain name -> Ip address.
### NS record 	
    Name Server Record Name Server  record -  
    This is used by top level domain servers like .com to direct traffic to the DNS Server that contacts DNS 
    records
### SOA Record	
     Start of Authority	N ame of the Server that supplied Data for the Zone
### DNS Record	
    Domain name Server Record	
		
### Top Level Domain	
    Domain Names 	.com, .in , .edu
### Domain Registers	
    Organizations That Supply 	Godaddy , Amazon etc 

### Alias Record		
    An ALIAS record is a virtual record type we created to provide CNAME-like behavior on apex domains.For example, if your domain is example.com and you 
    want it to point to a host name like myapp.herokuapp.com, you can’t use a CNAME record, but you can use an ALIAS record. The ALIAS record will 
    automatically resolve your domain to one or more A records at resolution time, and resolvers see your domain simply as if it had A records. C Name h 
    as wwww  Alias Records Does not have WWW.
