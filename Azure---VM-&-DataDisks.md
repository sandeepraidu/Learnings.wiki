### Virtual Machines:

    VM is associated to a NIC ( Network interface Card) 
    NIC is associated to Public ip and Private ip .
    VM is not directly Associated to ip address 
    Can attach NIC to a different VM 
    When you stop VM - Public ip address is deallocated Since its Dynamic by default . To constantly have a public IP - Configure it as Static IP 
    RDP Default port 3389
    To have a name to your Machine - Provide a DNS name under public ip Configurations to access publicly 
    DNS names remains unchanged even after you stop your VM - Only public ip gets changed.


### Data Disks:

    By Default when creating a VM os disk and temp disks are created. 
    OS disk - Where underlying OS is present premium SSD
    Temp disk - When you stop your VM - Content within Teamp data disk gets deleted 

    Ultra Disks,Premium SSD, Standard SSD, Standard HDD  ( -> costs,iops , throughput)

### Types of Data Disks: 
    unmanaged Data disks and Managed Data Disks:

    Unmanaged Datadisks: Need to use Storage Account to Manage our own Disks
    Managed Disks: Recommended and 99.9999% Availability and Managed by Azure 

### New disk Creation 
    Add data disks to your VM in Azure
    Log into VM -> Server Manager -> File and storage Services -> Disks-> Right click on the Disk -> Initialize the Disk -> Create New volume

    When Selecting a VM - It has Limitation on how many Data disks it can Have So Make sure to select proper Data Disk size for a VM 
    Can attach same disk to multiple Vm's

### Data Disk Snaphots:
    
     Can create Snapshot of Datadisk from a vm and Attach it to another VM Data disk as Snapshot. Thus The data residing on VM machine can be replicated
     in Multiple vm's
     Go to Data Disks to create Snapshots.
     Go to VM->Data Disks -> To attach or create new  datadisks snapshots.
     Snapshots are available to VM'S in same region

### Data disks Detachment:
      You cannot delete Data Disks before detaching from VM 


### Azure Backup
    1) VM ->Backup->Create A Azure recovery service -> Back up policy Daily  or Back up now .
       you can restore Files , Entire Vm , Restore Data disk from various Recovery points

### Soft Delete 
    Even if you delete a backup it stays for 14 days in-order to delete that immediately Change the Security settings
    Recovery Service vault -> Properties -> Security Settings -> Soft delete disable 

    Stop backup
    delete backup
    delete recovery Service  - Cannot delete recovery Service without deleting all backups


### Azure Disaster Recovery or Azure Site Recovery:
     Look at Below image for details

     https://user-images.githubusercontent.com/48413770/90322823-9c267380-df1e-11ea-8a5a-a8649085b3d9.png

     Vm is target not created. When you perform a Fail over depending on Retention points you choose VM are created in target Region
     usually replication is done in different region .
     Continue replication occurs through Cache Storage. So a Cache storage is required for the process


### Availability Set 

    When you host your virtual machines in Azure, you sometimes need to cater to the following
    An unplanned event wherein the underlying infrastructure fails unexpectedly. The failures could be attributed to network failures , local disk 
    failures or even rack failures.

    Planned maintenance events , wherein Microsoft needs to make planned updates to the underlying physical environment. In such cases , a reboot might 
    be required on your virtual machine.

    You can increase the availability of your application by making use of availability sets. Each virtual machine that is assigned to the availability 
    set is assigned a separate fault and update domain.

    Fault domains are used to define the group of virtual machines that share a common source and network switch. You can have up to 3 fault domains.
    Update domains are used to group virtual machines and physical hardware that can be rebooted at the same time. You can have up to 20 update domains.

    https://user-images.githubusercontent.com/48413770/90324314-bd915a80-df32-11ea-81b7-37b35e463728.png
    https://user-images.githubusercontent.com/48413770/90324327-e31e6400-df32-11ea-9dcc-9ca16a01c44b.png
    https://user-images.githubusercontent.com/48413770/90324369-840d1f00-df33-11ea-9586-c0b84f307215.png
    https://user-images.githubusercontent.com/48413770/90324400-0f86b000-df34-11ea-918e-cf1e4240800b.png

###  What happens if we try to delete the availability set as it is?

         we first have to ensure no virtual machine is associated with the availability set
         So to delete the availability set, you can first delete the virtual machines linked to the availability set and then go ahead and delete the 
         availability set.
    
### Azure Virtual Scale Sets

    The Service allows you to create and Manage a group of identical virtual Machines
    can be placed behind load balancer to distribute traffic
    vm increases and decreases on demand  it provides redundancy and improved performance / Auto scaling 



### Review on Availability Zones

   This features help provides better availability for your application by protecting them from datacenter failures.
   Each zone comprises of one or more data centers that has independent power, cooling, and networking
   Using Availability Zones, you can be guaranteed an availability of 99.99% for your virtual machines. You need to ensure that you have 2 or more 
   virtual machines running across multiple availability zones.


### Virtual Machine Image 
    When you create an Image out of VM - You can no longer use VM

### proximity placement groups
    Place Vm's in a proximity placements groups So to avoid latency - placing vm on different availability zones close to each other 

