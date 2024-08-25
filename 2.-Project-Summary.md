[Table of Contents](https://github.com/kysenosburn/KysenAndMalachaiCS55Final/wiki/Table-of-Contents)

### Secure Web Infrastructure for Medium-Sized Businesses

**Objective:**  
The primary objective of this project is to design and implement a secure web infrastructure capable of protecting a medium-sized (60-80 people) business's web applications from common cyber threats, including Distributed Denial of Service (DDoS) attacks, SQL injections, and various web exploits. Our solution primarily leverages Amazon Web Services (AWS) to provide robust security, scalability, and performance.

### Key Features and Functionality

1. **Web Application Protection:**
   - **Intrusion Prevention System (IPS) and Intrusion Detection System (IDS):**  
     We implemented Snort to monitor and analyze network traffic in real-time, preventing potential intrusions before they impact the web server. Snort acts as both IPS and IDS, ensuring any suspicious activity is blocked and reported.
   - **Web Application Firewall (WAF):**  
     AWS WAF is used to protect the web server from SQL injection, Cross-Site Scripting (XSS), and other common web exploits. This firewall filters and monitors HTTP requests, blocking malicious traffic before it reaches the application.
   - **DDoS Protection with CloudFront:**  
     CloudFront is integrated to enhance security and performance through its DDoS protection services, which prevent overwhelming traffic from reaching the web server.

2. **Secure Data Management:**
   - **S3 Buckets and Glacier Storage:**  
     We utilized AWS S3 Buckets for storing user data and website content, secured with appropriate IAM policies and encryption. Lifecycle rules are implemented to automatically transfer older data to S3 Glacier for cost-effective long-term storage.
   - **Encryption:**  
     Data is encrypted both at rest and in transit. Server-side encryption is used for data stored in S3, and SSL/TLS is employed for data transmitted across the network.

3. **Virtual Private Cloud (VPC) Setup:**
   - The project utilizes a VPC to isolate resources and secure internal communication between web servers and backend servers. Subnets, security groups, and network ACLs are configured to enforce the principle of least privilege across all instances.

4. **Elastic Load Balancer (ELB):**
   - An Elastic Load Balancer is set up to distribute incoming traffic across multiple EC2 instances, ensuring high availability and reliability of the web application. This component also integrates with AWS WAF to provide an additional layer of security.

5. **Comprehensive Monitoring:**
   - **AWS CloudFront and Snort Monitoring:**  
     Continuous monitoring is implemented through AWS CloudFront and Snort, with alerts configured for any suspicious activity, ensuring real-time response to potential threats.

### Use Cases

**Scenario 1: Defending Against a DDoS Attack**
   - In this scenario, an attacker attempts to overwhelm the web server with a high volume of HTTP requests. CloudFlare detects and mitigates the DDoS attack, while the ELB distributes legitimate traffic across EC2 instances, maintaining service availability.

**Scenario 2: Protecting Against SQL Injection**
   - An attacker tries to exploit a SQL injection vulnerability by inserting malicious code into a login form. AWS WAF intercepts and blocks the malicious request, preventing unauthorized access to the application’s database.

**Scenario 3: Secure Data Lifecycle Management**
   - As user data ages, it is automatically transitioned from an S3 bucket to Glacier storage based on lifecycle rules. This process ensures data is archived securely and cost-effectively, while still being retrievable when needed.

### Example Code Snippets

Here's the revised section with only the selected code snippets:

### Relevant Code Snippets

1. **Creating an S3 Bucket:**
   ```bash
   # Command to create an S3 bucket for storing user data
   aws s3api create-bucket --bucket my-user-data-bucket --region us-west-2 --create-bucket-configuration LocationConstraint=us-west-2

   # Applying default encryption to the S3 bucket
   aws s3api put-bucket-encryption --bucket my-user-data-bucket --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
   ```

2. **Configuring EC2 Security Groups:**
   ```bash
   # Creating a security group for the web server
   aws ec2 create-security-group --group-name WebServerSG --description "Security group for web server" --vpc-id vpc-12345678

   # Adding rules to allow HTTP, HTTPS, and SSH traffic
   aws ec2 authorize-security-group-ingress --group-id sg-12345678 --protocol tcp --port 80 --cidr 0.0.0.0/0
   aws ec2 authorize-security-group-ingress --group-id sg-12345678 --protocol tcp --port 443 --cidr 0.0.0.0/0
   aws ec2 authorize-security-group-ingress --group-id sg-12345678 --protocol tcp --port 22 --cidr 203.0.113.0/24  # Replace with your IP range
   ```

3. **Setting Up an Elastic Load Balancer (ELB):**
   ```bash
   # Create a target group for the ELB
   aws elbv2 create-target-group --name my-targets --protocol HTTP --port 80 --vpc-id vpc-12345678

   # Register EC2 instances with the target group
   aws elbv2 register-targets --target-group-arn arn:aws:elasticloadbalancing:us-west-2:123456789012:targetgroup/my-targets/1234567890123456 --targets Id=i-1234567890abcdef0 Id=i-0abcdef1234567890

   # Create an Application Load Balancer
   aws elbv2 create-load-balancer --name my-load-balancer --subnets subnet-12345678 subnet-87654321 --security-groups sg-12345678

   # Create a listener for the ELB
   aws elbv2 create-listener --load-balancer-arn arn:aws:elasticloadbalancing:us-west-2:123456789012:loadbalancer/app/my-load-balancer/50dc6c495c0c9188 --protocol HTTP --port 80 --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:us-west-2:123456789012:targetgroup/my-targets/1234567890123456
   ```

4. **Snort Configuration Example:**
   ```bash
   # Example Snort rule to detect and alert on a TCP SYN flood (DDoS attack)
   alert tcp any any -> any any (msg:"Possible SYN flood detected"; flags:S; threshold:type threshold, track by_src, count 20, seconds 10; sid:1000002; rev:1;)

   # Snort rule to detect SQL injection attempts
   alert tcp any any -> any 80 (msg:"SQL Injection Attempt"; content:"select"; nocase; http_uri; content:"from"; nocase; http_uri; pcre:"/(\%27)|(\')|(\-\-)|(\%23)|(#)/i"; sid:1000003; rev:1;)
   ```

5. **Creating a VPC with Subnets:**
   ```bash
   # Create a VPC
   aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC}]'

   # Create a public subnet
   aws ec2 create-subnet --vpc-id vpc-12345678 --cidr-block 10.0.1.0/24 --availability-zone us-west-2a --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PublicSubnet}]'

   # Create a private subnet
   aws ec2 create-subnet --vpc-id vpc-12345678 --cidr-block 10.0.2.0/24 --availability-zone us-west-2b --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PrivateSubnet}]'
   ```

### Relevant Screenshots

1. **VPC Configuration:**

2. **AWS WAF Rule Setup:**

