### SUDO  -- 
     Run a command with root previlages
### SUDO SU --- 
     to change username from root to a particular user that has root permissions.

### System modules 
    Linux YUM 
    Ubuntu/debian apt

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

### Look at contents in a file

    cat ansible.cfg  | head -20

### Copy files from another folder to current folder

     cp -r /etc/ansible/* .

### SSH into s Server
    ssh hostname@ip

### Look at all commands
     History 

### Create a user and password for user 

    useradd somerandomusername
    passwd someramomusername


### look for a specific variable in a file

    cat ansible.cfg | grep -i host_key

### search for a word in vi 
    / AND Search for word