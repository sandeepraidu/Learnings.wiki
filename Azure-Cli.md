### Sign into azure from azure cli
    cmd>az login 
    Sing into azure 

### get all resource groups from centralus
     az group list --query "[?location=='centralus']"


### Azure CLI for quickly creating a virtual machine

    az vm create --resource-group azuredemo --name demovm --image win2016datacenter --admin-username demousr --admin-password AzurePortal@123


