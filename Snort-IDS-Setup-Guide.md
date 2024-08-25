### Instruction Set: Adding Snort to an AWS EC2 Instance as an IDS

#### 1. **Pre-Lab Setup**
   1.1 **Launch an Ubuntu EC2 Instance:**
   - Create a new Ubuntu EC2 instance.
   - Name it with "IDS" to denote it as your IDS Server.
   - Increase the storage capacity from the default 8GB to 30GB.
   - Ensure you assign your key pair for SSH access.

   1.2 **Set Up the Instance:**
   - SSH into your instance using the command:
     ```bash
     ssh -i yourkey.pem ubuntu@<Public-IP-Server>
     ```
   - Install Apache and VSFTPD:
     ```bash
     sudo apt update
     sudo apt install apache2 vsftpd
     ```
   - Start the services and verify they are running:
     ```bash
     sudo systemctl start apache2
     sudo systemctl start vsftpd
     sudo systemctl status apache2
     sudo systemctl status vsftpd
     ```

   1.3 **Configure Security Groups:**
   - Update the security group with the following inbound rules:
     - Allow all ICMPv4 from any (0.0.0.0/0).
     - Allow all HTTP traffic from any.
     - Allow custom TCP on Port 21 from any.

   - Make a note of the subnet ID, IPv4 CIDR, and the instance's private and public IP addresses.

#### 2. **Installing Snort**
   2.1 **Install Snort:**
   - Elevate permissions:
     ```bash
     sudo -i
     ```
   - Install Snort:
     ```bash
     apt install snort
     ```
   - When prompted, set the `HOME_NET` to the subnet IPv4 CIDR documented earlier.

   2.2 **Verify Installation:**
   - Check the Snort version:
     ```bash
     snort -V
     ```
   - Navigate to the Snort configuration directory:
     ```bash
     cd /etc/snort
     ```

#### 3. **Configuration and Custom Rules**
   3.1 **Modify Configuration Files:**
   - Review and edit `snort.debian.conf` and `snort.conf` to ensure proper setup for your environment.
   - Update `snort.conf` to set the `ipvar HOME_NET` to your subnet IPv4 CIDR.
   - Add a custom classification in `classification.config`:
     ```bash
     config classification: COSC55-event, COSC55 Test Event,1
     ```

   3.2 **Create a Custom ICMP Rule:**
   - Edit `local.rules` to include a custom ICMP rule:
     ```bash
     alert icmp any any -> <Your_IDS-Server_Private_IP> any (msg:"<YourName(s)> IDS Server ICMP Test"; sid:1000001; rev:1; classtype:COSC55-event;)
     ```

   3.3 **Test the Custom Rule:**
   - Start Snort in IDS mode to display alerts:
     ```bash
     sudo snort -A console -k none -q -c /etc/snort/snort.conf
     ```
   - Generate ICMP traffic by pinging your IDS server from another instance or directly from your laptop.

#### 4. **Additional Custom Rules**
   4.1 **HTTP Connection Rule:**
   - Add a rule to detect HTTP connections to the Apache server:
     ```bash
     alert tcp any any -> <Your_IDS-Server_Private_IP> 80 (msg:"Remote HTTP Connection to Apache - <YourName(s)>"; sid:1000002; rev:1; classtype:COSC55-event;)
     ```

   4.2 **Failed FTP Login Rule:**
   - Create a rule for failed FTP login attempts:
     ```bash
     alert tcp <Your_IDS-Server_Private_IP> 21 -> any any (msg:"Failed FTP Login - <YourName(s)>"; content:"530 Login incorrect"; sid:1000003; rev:1; classtype:COSC55-event;)
     ```

#### 6. **Visual Examples**
- **Screenshots from the Lab:**
   - **ICMP Alerts:** Place a screenshot of the ICMP alerts triggered by the custom ICMP rule in section 3.3. Refer to Screenshot 1 from the CS 55 Class Lab 4-2.pdf file [oai_citation:4,CS 55 Class Lab 4-2.pdf](file-service://file-P1m7RiKrbbiDWIDAGCjxfciS).
   - **HTTP Alerts:** Add a screenshot showing HTTP alerts triggered by the HTTP rule in section 4.1. Refer to the relevant section from the CS 55 Class Lab 4-2.pdf file [oai_citation:3,CS 55 Class Lab 4-2.pdf](file-service://file-P1m7RiKrbbiDWIDAGCjxfciS).
   - **FTP Alerts:** Include a screenshot of the custom alert for failed FTP login attempts in section 4.2. This can also be referenced from the CS 55 Class Lab 4-2.pdf file [oai_citation:2,CS 55 Class Lab 4-2.pdf](file-service://file-P1m7RiKrbbiDWIDAGCjxfciS).
   - **Web Attacks:** Screenshots of alerts from the web-attacks.rules category can be added after testing in section 5. Refer to the instructions from the CS 55 Class Lab 4-2.pdf file [oai_citation:1,CS 55 Class Lab 4-2.pdf](file-service://file-P1m7RiKrbbiDWIDAGCjxfciS).
