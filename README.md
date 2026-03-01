
## Scalable Java Application on AWS Using Terraform

![java-aws](https://user-images.githubusercontent.com/106984297/219648306-42c0d544-f6e6-423d-9802-9f3d5eca43e8.png)
# Deploying a Scalable Java Application on AWS with Terraform

This project demonstrates how to deploy a production-ready, auto-scaling Java application on AWS using infrastructure-as-code with Terraform, along with automated AMI builds via Packer and Ansible.

## Application

The project uses the open-source **Spring PetClinic** app (Java Spring Boot) as the target application:
```
https://github.com/spring-projects/spring-petclinic
```

## Architecture Overview

The infrastructure is built around AWS auto-scaling capabilities:

- **Application Load Balancer (L7)** — routes incoming traffic across instances
- **Auto Scaling Group** — scales EC2 instances based on demand
- **RDS (MySQL)** — managed relational database backend
- **AWS Secrets Manager** — securely stores database credentials
- **CloudWatch** — collects and monitors application logs

## DevOps Toolchain

| Tool | Purpose |
|------|---------|
| Jenkins | CI/CD pipeline automation |
| Packer | AMI image building |
| Ansible | Configuration management |
| Terraform | Infrastructure provisioning |

## Deployment Workflow

1. **Build** the Java application artifact
2. **Bake an AMI** using Packer + Ansible with the app pre-installed and configured
3. **Set up logging** — configure the CloudWatch agent to tail application log files
4. **Provision infrastructure** with Terraform:
   - MySQL RDS instance (credentials stored in Secrets Manager)
   - Application Load Balancer
   - EC2 Launch Template referencing the custom AMI
   - Auto Scaling Group attached to the Load Balancer
5. **Validate** the deployment by hitting the Load Balancer endpoint
6. **Confirm logs** are streaming in CloudWatch

## References

- **Full project walkthrough:** [Deploy Scalable Java Applications on AWS Using Terraform](https://devopscube.com/deploy-java-applications-aws-autoscaling/)
- **RDS Password Rotation with Terraform:** [Advanced Web](https://advancedweb.hu/how-to-set-up-amazon-rds-password-rotation-with-terraform/)