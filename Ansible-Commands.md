### Install Ansible on Windows:

    The follow commands will be used during the installation process:
     You can simple copy and paste these line from this place.
    - Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
      Open Microsoft store and install ubuntu App
    - sudo apt-add-repository ppa:ansible/ansible
    - sudo apt-get install ansible
    - ansible --version


### Master Node : 
    Where we run the Ansible commands 
### Remote Node : 
    to which we execute the Ansible Commands

### etc/ansible:
     You can find Ansible.cfg , hosts , roles 

### Inventory:  
     You have All your Ip address , FQDN 
### Ansible.cfg : 
    you have all Passwords to connect to Remote Server

### Authentication to remote Server:
    1) Pass Authentication
    2) Password-less Authentication ( This is with SSH keys)

### Simple test the Configuration by running : 
    ansible all -m ping 


### Establish password Less Authentication between Master Node and Remote Nodes:

      vi etc/ssh/sshd_config 
      Make Sure password Authentication in Enabled to Yes 

     Master Node:
     ssh-keygen
     enter 
     enter
     ls root/.ssh/
     Two files get created.
     id_rsa
     id_rsa.pub

      copy files from Master to Remote from .ssh location where we generated the ssk-keys 
      ssh-copy-id remotehostusername@remotehostname
      add remote hostnames on Masternode along with username or else it gets connected to root user
      root@W1840678:/etc/ansible# vi hosts
      root@W1840678:/etc/ansible# ansible all -m ping


### Copy All ansible default Hosts and ansible.cfg file from default to your own location 

    47  mkdir my_ansible_prod
    49  cd my_ansible_prod/
    50  ls
    51  sudo  cp -r /etc/ansible/* .
    52  ls
    53  ls -ltr

### Disable hostkeycheckig
    host_key_checking in asinble.cfg make it to false



### Inventory:  Groups and groups of groups 

    [group1]
    10.0.1.2
    10.2.3.0

    [group2]
    10.2.55.6
    10.2.44.6
    10.2.3.4.

    [groupofgroups]:children
    group1
    group2

    ansible 10.0.1.2 -m ping 
    ansible group1 -m ping
    **ansible groupofgroup -m ping**


### Ansible.cfg file priority 

    1) environment variable on linux ansible_config
    2) Current directory where you are running ansible
    3) File present in home directory 
    4) file present in etc/ansible/ansible.cfg - Default ansible location 

### Simple Ansible Ad-hoc command:

  **  ansible [-i prod_inv]  server_name:group1:group2 -m module [-a argument_value]**


### How Ansible Works ?

      ANSIBLE_KEEP_REMOTE_FILES=1
      Home Directory it creates .ansible file with temp folder which has the python script that is being executed on the Remote Machine based on the
      module defined in the adhoc/paybook.

      Ansible follows Push Mech
      Anisble is a Agent-less Archt
 
      Ansible executes task on Managaed Nodes parallely but you can make it as serial by
      keeping **forks = 1** in ansible.cfg


### Adhoc Commands:
    **Copy** a file from local ansible server to remote Server 
       ansible all -m copy -a "src=./hosts dest=/tmp"

    ** Copy **a file from local ansible server to remote Server with backup of previous file
        ansible all -m copy -a "src=./hosts dest=/tmp backup=y"

    **Fetch **file from remote Server to local machine
         ansible all -m fetch -a "src=/home/ansadmin/demo.txt dest=./demo/{{investory_hostname}}_demo.txt flat=yes"

### File : Creat a file in a particular location 

       ansible db -m file -a "path=/tmp/hello.text state=touch" ------------ Create a file 
       ansible db -m file -a "path=/tmp/hello.text state=touch mode='0777'" --------------- create with permission 
       ansible db -m file -a "path=/tmp/hello.text state=absent" --------------- delete a file
       ansible db -m file -a "path=/tmp/hello.text state=directory" ------------  create directory 
       ansible db -m file -a "path=/etc/hello.text state=touch" -b  ------------ to run a command as SUDO/root privileges  


### Install packages on Linux machine 

    For linux
    ansible db -m yum -a "name=git/httpd state=latest" -b    install package 
    ansible db -m yum -a "name=git state=present" -b
    ansible db -m yum -a "name=git state=absent" -b  delete package 

    For Ubuntu/debian 
    ansible db -m apt -a "name=git/httpd state=latest" -b    install package 
    ansible db -m apt -a "name=git state=present" -b
    ansible db -m apt -a "name=git state=absent" -b  delete package 

### Ansible facts to gather information about remote nodes  we use SETUP module 
    ansible all -m setup 
    ansible all -m "filter=ansible_mounts"

### Custom Facts:
     To collect facts about different package versions like git httpd etc 
    https://www.youtube.com/watch?v=RIKI2AMCiK0&list=PL2qzCKTbjutIyQAe3GglWISLnLTQLGm7e&index=20


### Dynamic Inventory:
      if the ip's are not static and keeps changing after you restart the server we need to go with Dynamic Inventory 
       Dyanamic investory are already there for public cloud check out Ansible docs 
         https://www.youtube.com/watch?v=ZpAMGn-ZNkQ&list=PL2qzCKTbjutIyQAe3GglWISLnLTQLGm7e&index=22

### When ever you start a Server - it doesn't have SSH keys for password less Authentication 
    So best practice is to create a base image with Default ansible user name/password along with sharing keys from  master to remote with roor 
    permissions. When ever we are spinning up a new Server spin up with Base image So ansible can recognize 



### debug module
    block - block of codes for multiple tasks
    rescue  - execute the block only if some thing fails 
    ignore errors  - ignore error and execue blocks 
    always  - execute  a code always

    gather facts - custom facts , gather facts 
    hosts

    var 
    var hosts
     msg
     verbosity


    task 

    modules

     command  - do ls commnds
     yum  - package install 
     apt  - package install
     file
     copy  copy from source to remote 
     fetch - copy from remote to local 

     include
     import
     state  -present , absent , installed 
     when  - when to update  fact="xyz"



     name : display name
