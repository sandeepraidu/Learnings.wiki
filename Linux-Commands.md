### Find ip address on a Linux machine. Any of Below commands will work.

     ip route get 1.2.3.4 | awk '{print $7}'
     hostname -I | awk '{print $1}'
     curl ifconfig.me



### Make a Linux as webserver you can install Nginx webserver

    sudo apt-get update 
    sudo apt-get install nginx

### On windows you can install IIS to make it as webserver 
    Server Manager and choose roles and select option as webserver

### tool to induce stress on a machine to test CPU 

    sudo apt-get install - stress
    sudo stress --cpu 70