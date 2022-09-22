# In this guide you will follow the high level steps to deploy a K3S environment in Azure using Github Actions and Terraform.

### This lab is to be used in development environments only.

## Make sure you have all the prerequisites needed to follow this guide:
```
https://github.com/cloudk8swizard/csuazk8s/wiki/Labs-prerequisites
```

### Import this Github repository to your own Organization

* Steps to import the repository:
```
https://docs.github.com/en/get-started/importing-your-projects-to-github/importing-source-code-to-github/importing-a-repository-with-github-importer
```

* Repository to import ("Your old repository's clone URL"):
```
https://github.com/cloudk8swizard/csuazk8s.git
```
_The new repository should be "internal" or "private"_

### Get your Azure Active Directory "Tenant ID" (Check "Labs prerequisites" for the specific steps)

### Get your Azure "Subscription ID" (Check "Labs prerequisites" for the specific steps)

### Get the "Service Principal" values (Check "Labs prerequisites" for the specific steps)

### Setup the following Github secrets

* Steps to create Github Actions secrets:
```
https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository
```

1. Go to your Github Organization and select your repository
1. Under your repository name, click "Settings".
1. In the left sidebar, expand "Secrets".
1. In the left sidebar, click "Actions".
1. Click "New repository secret".
1. Type a name for your secret in the "Name" input box.
1. Enter the value for your secret in the "Secret" input box.
1. Click "Add secret".

* Repeat the previous steps to create the following secrets. Replace the values with your own information:
> * **azure_subscription_id** = "Subscription ID" (value of your Microsoft Azure Subscription ID)
> * **azure_client_id** = "appId" (value of the Service Principal ID)
> * **azure_client_secret** = "password" (value of the Service Principal password)
> * **azure_tenant_id** = "Tenant ID" (value of your Azure Active Directory Tenant ID)
> * **rancher_server_admin_password** = "XXXXXXX" (Add a password for the admin user of the Rancher server)
> * **prefix** = "XXX" (Add a prefix. Will be used before the name of all created resources)
> * **instance_type** = "Standard_DS4_v2" (Compute instance size used, minimum size "Standard_DS4_v2")

_Remove the quotes ("") when entering the value in the "Secret" input box_

### Enable Github Actions 

```
https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository#managing-github-actions-permissions-for-your-repository
```
_Select option "Allow all actions and reusable workflows"_

1. Go to your Github Organization and select your repository
1. Under your repository name, click "Settings".
1. In the left sidebar, expand "Actions".
1. In the left sidebar, click "General".
1. Under "Actions permissions", select "Allow all actions and reusable workflows".
1. Under "Actions permissions", click "Save"

### Execute the action workflow

1. Go to your Github Organization and select your repository
1. Under your repository name, click "Actions"
1. Click the workflow name "Deploy K3S in Azure using Github and Terraform"
1. In the right section of the workflow, expand "Run workflow"
1. Click the button "Run workflow"

_Allow the GitHub Action run for several minutes until the workflow finish before moving to the next step. The workflow job will display a green check flag if it was successful_

### Get the information of your new K3S environment in Azure

1. Go to your Github Organization and select your repository
1. Under your repository name, click "Actions"
1. Click the workflow "Deploy K3S in Azure using Github and Terraform"
1. Click the last workflow job under the "workflow run" section (will have the name "Deploy K3S in Azure using Github and Terraform")
1. In the left sidebar under "Summary" -> "Jobs", Click "Terraform rancher/azure" job
1. In the right side, scroll down and expand the step "Terraform Apply"
1. Under the step "Terraform Apply", scroll down to the bottom until you find the string "Outputs" (should be around line 707)
1. Copy and save the section with the following details (should be around line 709):

```
rancher_node_ip = "XX.XX.XX.XX"
rancher_server_url = "https://rancher.XX.XX.XX.XX.sslip.io/"
windows-workload-ips = []
workload_node_ip = "YY.YY.YY.YY"
```

### Log into Azure and validate that you have a new Resource group with the following name schema

```
<your-prefix>-rancher-quickstart
```

## Access your K3S environment

### Follow these instructions to access your K3S GUI environment in Azure

1. Open a browser and paste the "rancher_server_url"
> If you are using a Secure Azure environment and get an "ERR_CONNECTION_TIMED_OUT" when accessing the "rancher_server_url" website, your policies might have deleted the NSG rules required to access the environment. If that is the case, make sure you manually open the following ports: **TCP-443** and **TCP-6443**. More information in the following site:
```
https://learn.microsoft.com/en-us/azure/virtual-machines/windows/nsg-quickstart-portal#create-an-inbound-security-rule
```

1. Login to Rancher using the following details:
> Username: admin
> Password: <rancher_server_admin_password> (value used when creating your GitHub Secrets)

1. Locate the "Cluster" section in the main website (rancher_server_url/dashboard/home), and click "quickstart-azure-custom"
1. In the top right section click the icon "Download KubeConfig"
1. Save the file in the environment where you installed all the required tools for this guide.
1. In your environment, open Visual Studio Code (VSC) and the CLI Terminal
_Make sure the "kubectl" tools are installed in the VSC Terminal_
1. Check you have the correct Kubernetes context
```
kubectl --kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml config current-context
```
* In case everything is correct, you should see the following output in the CLI:
```
quickstart-azure-custom
```
1. _(Optional)_: Explore the K3S environment by following these commands:
```
kubectl --kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml get nodes
kubectl --kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml config get-contexts
kubectl --kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml config get-users 
kubectl --kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml get namespaces
kubectl --kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml get all --all-namespaces
```

* Additional information about accessing the Rancher environment:
```
https://docs.ranchermanager.rancher.io/v2.5/how-to-guides/advanced-user-guides/manage-clusters/access-clusters/use-kubectl-and-kubeconfig#accessing-clusters-with-kubectl-shell-in-the-rancher-ui
```

* Another option to access the K3S environment is by moving and renaming the KubeConfig file to your default kubeconfig context. Instructions:
```
https://jamesdefabia.github.io/docs/user-guide/sharing-clusters/
```
  * You should be able to execute any kubectl command without appending the argument "--kubeconfig <folder_where_you_saved_the_KubeConfig_file>/quickstart-azure-custom.yaml"
