# roboshop-eks

- This repo is used to create eksctl control node and eks managed nodes. 
- This version uses aws credentials stored in terraform.tfvars to provide permissions. 
- v2 will use IAM roles instead. 

**Needs:**

terraform.tfvars file with the following credentials.

```bash
aws_access_key = "your-access-key"
aws_secret_key = "your-secret-key"
ssh_password = "ssh-password"
```
Note:

.gitignore ignores terraform.tfvars file.


**`workstation.sh.tftpl`**

After Terraform creates the workstation instance, this script
- installs docker, 
- installs eksctl, 
- installs kubectl,
- installs kubens, 
- creates eks cluster.

When `terraform destroy` command is issued, remote-exec provisioner defined in [main.tf](main.tf) will destroy the cluster. 

To create cluster manually:
```bash
eksctl create cluster --config-file=eksctl.yaml
```
Check ~/.kube/config file to check the config of the cluser. If needed, to update kube context in ~/.kube/config after cluster is created, use the below command:

```bash
aws eks update-kubeconfig --name roboshop --region us-east-1
```
k8 authentication and authorisation config -> ~/.kube/config

Since kubens is installed in eks control node (workstation instance), use kubens command to set the default namespace.
```
kubens roboshop
```

To delete cluster manually:
```bash
eksctl delete cluster --config-file=eksctl.yaml
```