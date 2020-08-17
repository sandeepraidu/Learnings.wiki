### Azure Vnet - Virtual Network
 
### Subnet - 
    Logical Sub grouping on ip address

### NIC - 
    Network interface Card - Attached to VM - Packets flow through NIC from A VM 
    NIC gets attached to ip address 


### Network Security Groups - Deny All inbound , VM can talk to each other in Subnet , Allow traffic to all VM if they are behind Load Balancer

    HTTP 80 8080
    HTTPS 443
    RDP 3389
    PING ICMP
    Linux SSH 22

    NSG Can be at NIC , Subnet or VM Level .


### Allowing ICMP Traffic
    Let' say you want to test the ping request onto a virtual machine from your workstation. Remember a ping request is based on the ICMP protocol.
    As an example let' say you wanted to ping an Azure Windows virtual machine via its public IP address
    From the command prompt , let's try to ping the machine
    You will actually get a Request time out reply
    Let's implement the following steps to allow the ping request
    1) Firstly log onto the Azure Windows virtual machine and go to Windows Firewall with Advanced Security
    2) In Windows Firewall with Advanced Security , go to Inbound Rules and search for the rule "File and Printer Sharing (Echo Request - ICMPv4-In)"
    Right click on the rule and enable the rule
    3) Once the rule is enabled , go to the Network Security Groups for the virtual machine
    Go ahead and add an Inbound port rule
    In the Inbound security rule add the following details
    1. Here i am giving the source IP address of my workstation
    2. I am allowing ICMP traffic anywhere on the virtual network
    3. Mention the protocol as ICMP
    4. Place the Action a Allow
    5. Give a name for the rule
    6. Add the rule
    Now if you ping the virtual machine, you should get a response


### Application Security Groups 👍 

    VM1 , VM2 . VM3 Tied  to application Security Groups

    Nsg -> rule Application Security as Source and Destination as Any thing like Database.
        So the traffic is limited to  vms with in application Security group to Destination like database


### Load balancer and Application gateway

     Layer 4 and later 7 


### Vnet Peering 

     Virtual Network Peering

     Virtual Network Peering is used to connect two Azure virtual networks together via the backbone network.

     Azure supports connecting two virtual networks located in the same region or networks located across regions.

     Once you enable virtual network peering between two virtual networks, the virtual machines can then communicate via their private IP addresses 
     across the peering connection.

     You can also peer virtual networks that are located across different subscriptions.

     The virtual networks can't have overlapping CIDR blocks

