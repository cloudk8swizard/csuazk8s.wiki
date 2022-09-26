# Before executing the laboratories, make sure you have the following prerequisites

## The following tools are required if you want to run the laboratories and if you are working in a Windows environment

* **Windows Subsystem for Linux**
```
https://learn.microsoft.com/en-us/windows/wsl/install
```

* **A linux distribution for your WSL**
```
https://ubuntu.com/wsl
```

* **Azure CLI**
```
https://learn.microsoft.com/en-us/cli/azure/install-azure-cli
```

* **GIT**
```
https://git-scm.com/downloads
```

* **kubectl**
```
https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
```

* **Visual Studio Code**
```
https://code.visualstudio.com/
```

* **Visual Studio Code Extensions**
```
https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack
https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github
https://code.visualstudio.com/docs/azure/kubernetes
https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml
```

## Create a GitHub environment

```
https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account
```

## Azure requirements

* **An Azure account with sufficient permissions to create resources**
```
https://learn.microsoft.com/en-us/dotnet/azure/create-azure-account
```

* **Get your Azure Active Directory "Tenant ID"**
```
https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-how-to-find-tenant
```
_Copy and save the output. Will be needed in the K3S deployment guide._

* **Get your Azure "Subscription ID"**
```
https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id#find-your-azure-subscription
```
_Copy and save the output. Will be needed in the K3S deployment guide._

* **Create a "Service Principal" (SP) with Contributor role in your Azure subscription**
  - Create a Password-based authentication Service Principal:
  1. Login to Azure Shell or your local CLI with Azure tools
  2. Run the following command:
```
az ad sp create-for-rbac --name <yourServicePrincipalName> \
                         --role contributor \
                         --scopes /subscriptions/<yourSubscriptionID>
```
> * Replace the "yourServicePrincipalName" value with a "Service Provider" name of your choice.
> * Replace the "yourSubscriptionID" value with your Azure "Subscription ID".

    iii. Copy and save the output. Will be needed in the K3S deployment guide. Output example:

```
{
  "appId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXX",
  "displayName": "XXXXXXX",
  "password": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  "tenant": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXX"
}
```
_Aditional information about the SP creation:_
```
https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli#password-based-authentication
```