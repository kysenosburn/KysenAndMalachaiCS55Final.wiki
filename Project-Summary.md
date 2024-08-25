### Project Summary

**Project Title:** Secure Web Infrastructure for Medium-Sized Businesses

**Objective:**  
The primary objective of this project is to design and implement a secure web infrastructure capable of protecting a medium-sized business's web applications from common cyber threats, including Distributed Denial of Service (DDoS) attacks, SQL injections, and various web exploits. Our solution leverages Amazon Web Services (AWS) to provide robust security, scalability, and performance.

### Key Features and Functionality

1. **Web Application Protection:**
   - **Intrusion Prevention System (IPS) and Intrusion Detection System (IDS):**  
     We implemented Snort to monitor and analyze network traffic in real-time, preventing potential intrusions before they impact the web server. Snort acts as both IPS and IDS, ensuring any suspicious activity is blocked and reported.
   - **Web Application Firewall (WAF):**  
     AWS WAF is used to protect the web server from SQL injection, Cross-Site Scripting (XSS), and other common web exploits. This firewall filters and monitors HTTP requests, blocking malicious traffic before it reaches the application.
   - **DDoS Protection with Cloudflare:**  
     Cloudflare is integrated to enhance security and performance through its DDoS protection services, which prevent overwhelming traffic from reaching the web server.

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
   - **AWS CloudWatch and Snort Monitoring:**  
     Continuous monitoring is implemented through AWS CloudWatch and Snort, with alerts configured for any suspicious activity, ensuring real-time response to potential threats.

### Use Cases

1. **Scenario 1: Defending Against a DDoS Attack**
   - In this scenario, an attacker attempts to overwhelm the web server with a high volume of HTTP requests. Cloudflare detects and mitigates the DDoS attack, while the ELB distributes legitimate traffic across EC2 instances, maintaining service availability.

2. **Scenario 2: Protecting Against SQL Injection**
   - An attacker tries to exploit a SQL injection vulnerability by inserting malicious code into a login form. AWS WAF intercepts and blocks the malicious request, preventing unauthorized access to the application’s database.

3. **Scenario 3: Secure Data Lifecycle Management**
   - As user data ages, it is automatically transitioned from an S3 bucket to Glacier storage based on lifecycle rules. This process ensures data is archived securely and cost-effectively, while still being retrievable when needed.

### Example Implementation

```bash
# Sample command to create a secure VPC in AWS
aws ec2 create-vpc --cidr-block 10.0.0.0/16 --region us-west-2

# Snort configuration snippet for IPS
alert icmp any any -> any any (msg:"ICMP test detected"; sid:1000001; rev:1;)
```

### Screenshots

1. **VPC Configuration:**
   ![VPC Setup Screenshot](link-to-vpc-screenshot)

2. **AWS WAF Rule Setup:**
   ![WAF Rule Setup Screenshot](link-to-waf-screenshot)

3. **CloudWatch Monitoring:**
   ![CloudWatch Monitoring Screenshot](link-to-cloudwatch-screenshot)

This project provides a robust, scalable, and secure solution for medium-sized businesses to protect their web infrastructure from modern cyber threats. The integration of AWS services ensures that the system remains resilient, secure, and performant, offering peace of mind to businesses concerned about the safety of their online operations.