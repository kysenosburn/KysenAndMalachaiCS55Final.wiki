Here's a comprehensive guide on setting up Snort as an Intrusion Prevention System (IPS) on an AWS EC2 instance, including instructions for testing and relevant screenshots you should capture:

### **1. Launch an EC2 Instance**

**Instructions:**

- Log in to the AWS Management Console.
- Navigate to EC2 and launch a new instance.
  - **AMI**: Choose a Linux distribution like Ubuntu or Amazon Linux 2.
  - **Instance Type**: Select an instance type, e.g., `t2.medium`.
  - **Key Pair**: Create or select an existing key pair.
  - **Network Settings**: Ensure the instance is in the appropriate VPC and assign a public IP.

**Screenshots to Take:**

- Screenshot of the EC2 dashboard with the instance details.
- Screenshot of the instance configuration, including instance type and network settings.

### **2. SSH into the EC2 Instance**

**Instructions:**

- SSH into your EC2 instance using the following command:
  ```bash
  ssh -i /path/to/your-key.pem ubuntu@your-instance-public-ip
  ```

**Screenshots to Take:**

- Screenshot of the terminal after successfully connecting to the EC2 instance.