### Find ip address on a Linux machine. Any of Below commands will work.

     ip route get 1.2.3.4 | awk '{print $7}'
     hostname -I | awk '{print $1}'
     curl ifconfig.me
