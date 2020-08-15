### Connect to Azure from Poweshell
    powershell>Connect-AzAccount
    

###  Get all Azure resource groups
    Get-AzResourceGroup -Location Centralus



### PowerShell command for quickly creating a virtual machine

    New-AzVm -ResourceGroupName azuredemo -Name backupvm -Location CentralUS -Image win2016datacenter -Credential (Get-Credential)

    After you execute the command it asks for User name and password on FLY

### PowerShell command for adding a data disk
    $resourcegroup = 'azuredemo'
    $machinename = 'demovm'
    $location = 'Central US'
    $storageType = 'Premium_LRS'
    $dataDiskName = 'newdisk01'
    $dataDiskSize = 10

    $datadiskConfig = New-AzDiskConfig -SkuName $storageType -Location $location -CreateOption Empty -DiskSizeGB $dataDiskSize
    $dataDisk01 = New-AzDisk -DiskName $dataDiskName -Disk $datadiskConfig -ResourceGroupName $resourcegroup
    $vm = Get-AzVM -Name $machinename -ResourceGroupName $resourcegroup
    $vm = Add-AzVMDataDisk -VM $vm -Name $dataDiskName -CreateOption Attach -ManagedDiskId $dataDisk01.Id -Lun 1
    Update-AzVM -VM $vm -ResourceGroupName $resourcegroup




### Please create a new file as "InstallIIS.ps1" and place the following commands in the file

    import-module servermanager
    add-windowsfeature web-server -includeallsubfeature

     you can install custom script extension on VM - Max execution time is 90  min
     Note : the custom Script needs to be on the Storage Account
      Create a Storage Account or github
      upload custom Script
      Go to Vm 
      Go to extension -> custom Script -> Select the script from storage account . Above is to install IIS on windows without logging into Windows.
 