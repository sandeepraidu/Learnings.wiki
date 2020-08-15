### Connect to Azure from Poweshell
    powershell>Connect-AzAccount
    

###  Get all Azure resource groups
    Get-AzResourceGroup -Location Centralus



### PowerShell command for quickly creating a virtual machine

New-AzVm -ResourceGroupName azuredemo -Name backupvm -Location CentralUS -Image win2016datacenter -Credential (Get-Credential