[Table of Contents](https://github.com/kysenosburn/KysenAndMalachaiCS55Final/wiki/Table-of-Contents)

### System Digram

![COSC55 Milestone 2 Diagram](https://github.com/user-attachments/assets/5158d39c-14f6-4827-895c-07925c0c2257)
https://drive.google.com/file/d/1HPZDljJWyK3Arr-CuSjkvMagjGqNM-3L/view?usp=sharing

### System Parts:

**1. VPC Setup**

Create a VPC subnet for secure internal communication, including web server and backend servers
Encrypt data moving between web server and backend

**2. S3 Bucket Setup**

Create two S3 Standard Buckets
One for user data and dynamic content
One for static website content
Create a S3 Glacier Bucket for storing archived data and web content
S3 Buckets use Cloud Service managed keys

**3. EC2 Instance Setup**

Create an EC2 Ubuntu instance with Apache downloaded to serve as the web server
Create security group for web server
Take any IP address, but restrict to port 80, and restrict SSH port to 22
Create three EC2 Ubuntu instances as backend servers
Create a strict security group for backend servers
Only allow IP addresses of dedicated IT computers. SSH keys live on those IT computers

**4. Elastic Load Balancer (ELB) Setup**

Configure ELB settings to route different kinds of traffic to respective servers

**5. Web Application Firewall (WAF) Setup**

Start WAF and add web server’s IP address to list

**6. Intrusion Prevention System (IPS) and Intrusion Detection System (IDS) Setup**

Use Snort as both and IPS and IDS for our web server’s traffic
Run from dedicated security server on backend
Configure network interfaces to capture traffic.
Ensure Snort can process packets from the desired network segments.

**7. CloudFront Setup**

Connect CloudFront services to web server, preventing web server bandwidth from being overwhelmed