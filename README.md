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