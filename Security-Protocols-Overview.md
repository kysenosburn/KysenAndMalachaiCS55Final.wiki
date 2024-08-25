[Table of Contents](https://github.com/kysenosburn/KysenAndMalachaiCS55Final/wiki/Table-of-Contents)

The goal of our project is to provide a web infrastructure protected against common web attacks. We identified the attacks we would need to protect against -- **DDoS attacks, SQL injection, and web exploits** -- and created a framework through AWS that would protect against them. We integrated Snort as an intrusion prevention system to analyze network traffic and prevent suspicious behavior, Amazon's WAF as a firewall that defends against SQL injection, XSS, and common web exploits, and Amazon's CloudFlare as an anti-DDoS measure with its extreme unlikelihood of being overwhelmed. These security measures layer the web server, working together to prevent downtime and ensure the server's availability and the web resources' durability. <br> <br>
We also provide a simple framework for data lifecycle rules, allowing a business to store data in S3 buckets and transfer that data to the S3 Glacier over time, all within the secure environment of AWS. 
- **IPS/IDS (Snort):**  
  Implement Snort to monitor and analyze traffic in real-time, preventing and alerting on potential intrusions. This solution will be placed at the network’s edge, analyzing incoming packets before they reach internal systems.

- **WAF (Web Application Firewall):**  
  Deploy AWS WAF to protect the web server from common threats like SQL injection, XSS, and other web exploits. This layer will filter and monitor HTTP requests, blocking malicious traffic before it impacts the application.

- **Cloudflare:**  
  Utilize Cloudflare to enhance both the security and performance of web content delivery. Cloudflare’s built-in DDoS protection, WAF, and SSL/TLS encryption will secure the web servers and S3 buckets.

- **VPC (Virtual Private Cloud):**  
  Design a secure VPC to isolate resources, using subnets, security groups, and network ACLs to control traffic. Ensure all instances within the VPC follow the principle of least privilege.

- **S3 Buckets:**  
  Secure S3 Buckets with appropriate IAM policies, encryption (both in-transit and at-rest), and bucket policies. Implement lifecycle rules for data archiving in Glacier.

- **Encryption:**  
  Implement server-side encryption for data at rest and use SSL/TLS for data in transit across all layers of the architecture.

- **Security Workflow:**  
  - **User Request Flow:** Users access the web application through CloudFront, which forwards requests to the WAF for inspection. Clean traffic proceeds to the web server, while IPS/IDS monitors for intrusions.
  - **Data Handling:** Secure data flow between the application servers and S3 buckets using encryption and access control. Archived data is securely stored in Glacier with controlled access.
  - **Monitoring and Alerts:** Continuous monitoring is in place through Snort and AWS CloudWatch, with alerts configured for any suspicious activity.