[Table of Contents](https://github.com/kysenosburn/KysenAndMalachaiCS55Final/wiki/Table-of-Contents)

## Setting up Snort as an IDS

#### **Step 1: Launch and Prepare the Ubuntu EC2 Instance**

1. **Launch an Ubuntu EC2 Instance:**
   - **Instance Name:** Include `IDS` in the name to signify its purpose.
   - **Storage:** Increase the storage capacity from 8GB to 30GB.
   - **Key Assignment:** Ensure you assign your SSH key so you can access the instance via SSH.

2. **SSH into Your Instance:**
   - Use the following command (replace `yourkey.pem` and `public-ip-server` with your actual key and server IP):
     ```bash
     ssh -i yourkey.pem ubuntu@public-ip-server
     ```

3. **Install and Start Required Services:**
   - **Apache:**
     ```bash
     sudo apt update
     sudo apt install apache2
     sudo systemctl start apache2
     sudo systemctl status apache2
     ```

4. **Modify `index.html` in Apache Directory:**
   - Navigate to `/var/www/html` and modify the `index.html` file:
     ```bash
     cd /var/www/html
     sudo nano index.html
     ```
   - Include your name and reference to the COSC55 IDS Lab in the `index.html` file.
   - Save and close the file.

5. **Test Connectivity:**
   - Test connectivity using the public IP of your IDS server from your browser by navigating to `http://Your_IDS_Server_Public_IP`.
   - Ensure the modified `index.html` file loads correctly in the browser.

6. **Install and Start VSFTPD (File Transfer Protocol Service):**
   ```bash
   sudo apt install vsftpd
   sudo systemctl start vsftpd
   sudo systemctl status vsftpd
   ```

7. **Security Group Configuration:**
   - Update the security group associated with your instance to include the following Inbound Rules:
     - **ICMPv4:** Allow all from `0.0.0.0/0`.
     - **HTTP:** Allow all (if not already allowed).
     - **Custom TCP (Port 21):** Allow all.

8. **Document AWS Information:**
   - **Subnet ID and IPv4 CIDR:** Note these from your instance details.
   - **Private and Public IP Addresses:** Document both for use in configuration and rules.

#### **Step 2: Install Snort on the IDS Server**

1. **Elevate Permissions:**
   ```bash
   sudo -i
   ```
   
2. **Install Snort:**
   ```bash
   apt update
   apt install snort
   ```
   - During installation, set `HOME_NET` to the subnet IPv4 CIDR documented earlier.

3. **Verify Installation:**
   - Check Snort version to ensure correct installation:
     ```bash
     snort -V
     ```
   
4. **Navigate to Snort Configuration Directory:**
   ```bash
   cd /etc/snort
   ```
   - Review `snort.debian.conf`, `classification.config`, and `snort.conf`.
   - Ensure `HOME_NET` in `snort.conf` matches your subnet IPv4 CIDR.
   
5. **Edit Classification Config:**
   - Add a custom event type:
     ```bash
     config classification: COSC55-event, COSC55 Test Event,1
     ```
   
6. **Test Snort Configuration:**
   ```bash
   sudo snort -T -c /etc/snort/snort.conf
   ```
   - Ensure you see "Snort successfully validated the configuration" at the end.

#### **Step 3: Create Custom Snort Rules for IDS**

1. **Custom Rule #1 - ICMP Test:**
   - Edit `/etc/snort/rules/local.rules`:
     ```bash
     alert icmp any any -> Your_IDS-Server_Private_IP any (msg:"YourName IDS Server ICMP Test"; sid:1000001; rev:1; classtype:COSC55-event;)
     ```
   - Start Snort in IDS mode:
     ```bash
     sudo snort -A console -k none -q -c /etc/snort/snort.conf
     ```
   - Generate traffic by pinging the IDS server from another instance or directly from your laptop.

2. **Custom Rule #2 - HTTP Connection:**
   - Add a rule to detect HTTP connections:
     ```bash
     alert tcp any any -> Your_IDS-Server_Private_IP 80 (msg:"YourName Remote HTTP Connection to Apache"; sid:1000002; rev:1; classtype:COSC55-event;)
     ```
   - Generate traffic by accessing the IDS server's Apache service via HTTP.

3. **Custom Rule #3 - Failed FTP Login:**
   - Create a rule to detect failed FTP logins:
     ```bash
     alert tcp 172.31.86.87 21 -> any any (msg:"Failed FTP Login – YourName Server"; content:"530 Login incorrect"; sid:1000003; rev:1; classtype:COSC55-event;)
     ```
   - Trigger the rule by attempting a login with an incorrect password.

## (Optional) How to Configure Snort as an IPS

**See the [official Snort website](https://snort.org) and documentation for how to set it up as an IPS depending on the version of Snort you have installed on your web servers.**