C:\Users\Kevin>terraform --version
'terraform' is not recognized as an internal or external command

Solution: Added terraform.exe to C:\terraform and added it to PATH. Verified with terraform -v

C:\Users\Kevin>terraform plan

Error: subscription ID could not be determined and was not specified
Solution: Logged in via Azure CLI:

az login
az account list --output table
az account set --subscription "<SubscriptionId>"

C:\Users\Kevin>terraform apply
azurerm_public_ip.pip: Creating...

Error: static IP allocation must be used when creating Standard SKU public IP addresses
Solution: Changed allocation_method = "Static" in main.tf public IP resource

C:\Users\Kevin>terraform apply
azurerm_linux_virtual_machine.vm: Creating...

Error: at least one admin_ssh_key must be specified when disable_password_authentication is true
Solution: Generated SSH key with:

ssh-keygen -t rsa -b 4096 -f C:\Users\Kevin.ssh\id_rsa

Added public key to main.tf:

admin_ssh_key {
username = "azureuser"
public_key = file("C:/Users/Kevin/.ssh/id_rsa.pub")
}

Syntax error encountered:

username = "azureuser

Solution: Added closing quote:

username = "azureuser"

C:\Users\Kevin>git commit -m "Initial commit"

Error: nothing to commit (create/copy files and use "git add" to track)
Solution:

git add .
git commit -m "Initial commit with Terraform files"
git push origin main