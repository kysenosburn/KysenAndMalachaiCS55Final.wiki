### Instruction Set for Setting Up and Testing Snort as an IDS and IPS on an AWS Instance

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

#### **Step 4: Configure Snort for IPS Mode**

1. **Switch to Snort Directory:**
   - Ensure you are in the Snort configuration directory:
     ```bash
     cd /etc/snort
     ```

2. **Modify `snort.conf` for Inline Mode:**
   - Open the `snort.conf` file:
     ```bash
     sudo nano /etc/snort/snort.conf
     ```
   - Enable inline mode by adding the following line near the top of the file (below the `ipvar` settings):
     ```bash
     config policy_mode:inline
     ```
   - Save and close the file.

3. **Install Required Packages for Inline Mode:**
   - Install the `daq` library, which Snort uses to interact with network interfaces:
     ```bash
     sudo apt install libdaq-dev
     ```

4. **Enable NFQUEUE Support:**
   - Snort needs to interact with the Linux kernel's Netfilter queue (NFQUEUE) to drop or modify packets:
     ```bash
     sudo iptables -I INPUT -j NFQUEUE --queue-num 0
     sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0
     sudo iptables -I FORWARD -j NFQUEUE --queue-num 0
     ```
   - These commands insert rules into the iptables, directing network traffic to the NFQUEUE for Snort to process.

5. **Test Snort Configuration in IPS Mode:**
   - Run Snort in test mode to ensure everything is set up correctly:
     ```bash
     sudo snort -T -c /etc/snort/snort.conf --daq nfq --daq-mode inline
     ```
   - Ensure the configuration passes without errors.

#### **Step 5: Start and Test Snort in IPS Mode**

1. **Start Snort as an IPS:**
   - Launch Snort with the following command:
     ```bash
     sudo snort -A console -Q --daq nfq --daq-mode inline -c /etc/snort/snort.conf
     ```
   - Here:
     - `-A console` prints alerts to the console.
     - `-Q` puts Snort in inline mode.
     - `--daq nfq` specifies the Data Acquisition (DAQ) method.
     - `--daq-mode inline` ensures Snort operates as an IPS.

2. **Create and Test Blocking Rules:**
   - **Example Rule to Block ICMP:**
     - Add the following rule to `/etc/snort/rules/local.rules` to block ICMP traffic:
       ```bash
       drop icmp any any -> any any (msg:"Blocking ICMP Traffic"; sid:1000004; rev:1;)
       ```
     - Save the rule, and restart Snort in IPS mode with the command provided above.

   - **Generate ICMP Traffic:**
     - From another machine or terminal, try pinging the server:
       ```bash
       ping Your_IDS_Server_Public_IP
       ```
     - The pings should fail, and Snort should display a message indicating that the ICMP traffic was blocked.

3. **Create and Test HTTP Blocking Rules:**
   - **Example Rule to Block Specific HTTP Traffic:**
     - Add the following rule to block HTTP requests to a specific page:
       ```bash
       drop tcp any any -> Your_IDS_Server_Private_IP 80 (msg:"Blocking HTTP Access to /testpage"; content:"/testpage"; sid:1000005; rev:1;)
       ```
     - Restart Snort in IPS mode.

   - **Generate HTTP Traffic:**
     - Attempt to access `http://Your_IDS_Server_Public_IP/testpage` from a browser.
     - The connection should be dropped, and Snort should display an alert indicating the HTTP traffic was blocked.

4. **Verify Rule Effectiveness:**
   - Check the effectiveness of your blocking rules by trying to access services or send traffic that should be blocked.
   - Ensure that only the intended traffic is being blocked and that legitimate traffic is allowed.

#### **Step 6: (Optional) Automate Snort Startup**

1. **Create a Systemd Service:**
   - Create a new service file for Snort:
     ```bash
     sudo nano /etc/systemd/system/snort-ips.service
     ```
   - Add the following content:
     ```bash
     [Unit]
     Description=Snort IPS Service
     After=network.target

     [Service]
     ExecStart=/usr/local/bin/snort -Q --daq nfq --daq-mode inline -c /etc/snort/snort.conf
     ExecReload=/bin/kill -HUP $MAINPID
     Restart=on-failure

     [Install]
     WantedBy=multi-user.target
     ```
   - Save and close the file.

2. **Enable and Start the Service:**
   - Enable the service to start on boot:
     ```bash
     sudo systemctl enable snort-ips
     ```
   - Start the service:
     ```bash
     sudo systemctl start snort-ips
     ```

3. **Check the Service Status:**
   - Verify that the Snort IPS service is running:
     ```bash
     sudo systemctl status snort-ips
     ```

This structured instruction set provides a comprehensive guide to setting up Snort as both an IDS and an IPS on your AWS instance, with clearly defined steps and subsections to facilitate easy implementation and testing.