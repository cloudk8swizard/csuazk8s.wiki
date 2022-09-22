# In this guide you will follow the high level steps to deploy a K3S environment in Azure using Github Actions and Terraform.

### This lab is to be used in development environments only.

## Make sure you have all prerequisites needed to follow this guide:

```
https://github.com/cloudk8swizard/csuazk8s/wiki/Labs-prerequisites
```

### Import this Github repository

* Steps to import the repository:
```
https://docs.github.com/en/get-started/importing-your-projects-to-github/importing-source-code-to-github/importing-a-repository-with-github-importer
```

* Repository to import ("Your old repository's clone URL"):
```
https://github.com/cloudk8swizard/csuazk8s.git
```
_The new repository should be "internal" or "private"_

### Get your Azure Active Directory Tenant ID

* Steps to find your Tenant ID:
```
https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-how-to-find-tenant
```

* Copy and save the output since you will need it in next steps.

### Get your Azure Subscription ID:

* Steps to find your Subscription ID:
```
https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id#find-your-azure-subscription
```

* Copy and save the output since you will need it in next steps.

### Create a Service Principal with contributor role in your Azure subscription

* Create a Password-based authentication Service Principal:
```
https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli#password-based-authentication
```
_Make sure you select the role "contributor"_

_Example:_
```
az ad sp create-for-rbac --name <yourServicePrincipalName> \
                         --role contributor \
                         --scopes /subscriptions/<yourSubscriptionID>/resourceGroups/<yourResourceGroupName>
```

* Copy and save the output since you will need it in next steps

### Setup the following Github secrets

* Steps to create Github Actions secrets:
```
https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository
```

1. Go to your Github Organization and select your repository
2. Under your repository name, click  "Settings".
3. In the left sidebar, expand "Secrets".
4. In the left sidebar, click "Actions".
5. Click "New repository secret".
6. Type a name for your secret in the Name input box.
7. Enter the value for your secret.
8. Click Add secret.

* Repeat the previous steps to create the following secrets. Replace the values with your own information:
> * azure_subscription_id = (Your Microsoft Azure Subscription ID)
> * azure_client_id = "appId" value of the Service Principal. (Microsoft Azure Client ID).
> * azure_client_secret = "password" value of the Service Principal. (Microsoft Azure Client Secret).
> * azure_tenant_id = Paste the Azure Active Directory Tenant ID number. (Microsoft Azure Tenant ID).
> * rancher_server_admin_password = XXXXXXX .(Admin password for created Rancher server).
> * prefix = XXX. (Prefix for all created resources).
> * instance_type = "Standard_DS4_v2". (Compute instance size used, minimum size "Standard_DS4_v2").

### Enable Github Actions 

* Select option "Allow actions created by GitHub"

```
https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
```

### Execute workflow

1. Go to Github "Actions"
2. Select workflow "Deploy K3S in Azure using Github and Terraform"
3. Click button "Run workflow"

### Check the output of action step "Terraform Apply"

1. Go to Github "Actions".
2. Click workflow "Deploy K3S in Azure using Github and Terraform".
3. Click the last workflow job.
4. Click job "Terraform rancher/azure".
5. Click "Terraform Apply" step.
6. Go to the end of the step output.
7. Copy and save the following section:

```
rancher_node_ip = "<k3s-master-public-ip>"
rancher_server_url = "https://rancher.<k3s-master-public-ip>.sslip.io/"
windows-workload-ips = []
workload_node_ip = "k3s-worker-public-ip"
```

### Login to Azure and validate that you have a new Resource group with the following name schema

```
<prefix>-rancher-quickstart
```

## Access your K3S environment

### Follow these instructions to access your K3S GUI environment

* Open a browser and paste the "rancher_server_url"
* Follow these steps to download a Kubeconfig file:

> https://docs.ranchermanager.rancher.io/v2.5/how-to-guides/advanced-user-guides/manage-clusters/access-clusters/use-kubectl-and-kubeconfig#accessing-clusters-with-kubectl-shell-in-the-rancher-ui

* You may move and rename the file to be your default kubeconfig context or point kubectl to use the downloaded context. Follow these instructions:

> https://jamesdefabia.github.io/docs/user-guide/sharing-clusters/

* You should be able to execute any kubectl command at this point.
