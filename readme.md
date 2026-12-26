A practical Infrastructure as Code project that provisions a complete AWS environment with Terraform and automatically configures the resulting EC2 instance with Ansible.

The project demonstrates the separation between infrastructure provisioning and operating-system configuration:

Terraform creates and manages the AWS infrastructure.
Ansible configures the EC2 operating system and deploys nginx.
A Bash integration script dynamically passes the Terraform-created EC2 address to Ansible.
