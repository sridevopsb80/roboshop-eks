# roboshop-eks

This repo is used to create eksctl control node and eks managed nodes. This version uses aws credentials stored in terraform.tfvars to provide permissions. v2 will use IAM roles instead. 

Needs:

terraform.tfvars file with the following credentials.

```bash
aws_access_key = "your-access-key"
aws_secret_key = "your-secret-key"
ssh_password = "ssh-password"
```
Note:

.gitignore ignores terraform.tfvars file.


To create cluster:
```bash
eksctl create cluster --config-file=eksctl.yml
```
Check ~/.kube/config file to check the config of the cluser. If needed, to update kube context in ~/.kube/config after cluster is created, use the below command:

```bash
aws eks update-kubeconfig --name roboshop --region us-east-1
```
k8 authentication and authorisation config -> ~/.kube/config


To delete cluster:
```bash
eksctl delete cluster --config-file=eksctl.yml
```