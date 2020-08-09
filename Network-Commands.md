### Ports listening in a domain:
    CMD>netstat -an |find /i "listening"

### check connection using port and ip ( install telnet from windows- Google how to install telnet) 
    telnet> open ip port


### check connection using ip
    cmd> ping ip 

### Steps to kill process running on port 8080 in Windows,
    netstat -ano | findstr < Port Number >
    taskkill /F /PID < Process Id >