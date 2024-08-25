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

## How to Configure Snort as an IPS

**See the official Snort website and documentation for how to set it up as an IPS depending on the version of Snort you have installed on your web servers**

### Step 1: Prepare Your Network for Snort IPS Mode

1. **Enable NFQUEUE Support:**
   - Snort 2.9.20 uses Netfilter’s NFQUEUE to interact with network traffic in IPS mode. Set up iptables rules to route traffic through NFQUEUE:
     ```bash
     sudo iptables -I INPUT -j NFQUEUE --queue-num 0
     sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0
     sudo iptables -I FORWARD -j NFQUEUE --queue-num 0
     ```
   - These rules ensure that all incoming, outgoing, and forwarded packets are sent to the NFQUEUE for Snort to process.

### Step 2: Configure Snort for IPS Mode

1. **Edit the Snort Configuration File (`snort.conf`):**
   - Open the Snort configuration file using a text editor:
     ```bash
     sudo nano /etc/snort/snort.conf
     ```
   - Ensure that Snort is set up to operate in inline mode. Specifically, make sure the following directives are set:
     - **For `ipvar HOME_NET` and `EXTERNAL_NET`:** Set these variables to the appropriate network ranges. `HOME_NET` should be your protected network (e.g., `any` or your local subnet), and `EXTERNAL_NET` should be everything else (e.g., `!HOME_NET`):
       ```bash
       ipvar HOME_NET any
       ipvar EXTERNAL_NET !$HOME_NET
       ```
     - **Enable Inline Mode:** Ensure Snort is configured to process packets inline:
       ```bash
       config policy_mode:inline
       ```
     - **Include Rules:** Ensure you are including the necessary rules for IPS operation:
       ```bash
       include $RULE_PATH/local.rules
       include $RULE_PATH/community.rules
       ```
   
2. **Save and Exit:**
   - After making these changes, save the file and exit nano.

### Step 3: Run Snort in IPS Mode

1. **Start Snort in IPS Mode:**
   - Run Snort with the necessary flags for IPS:
     ```bash
     sudo snort -Q --daq nfq --daq-mode inline -c /etc/snort/snort.conf -i <interface_name>
     ```
   - Here’s what the options mean:
     - `-Q` puts Snort in inline mode.
     - `--daq nfq` specifies that Snort should use NFQUEUE as the DAQ module.
     - `--daq-mode inline` ensures Snort processes packets inline as an IPS.
     - `-c /etc/snort/snort.conf` tells Snort to use your configuration file.
     - `-i <interface_name>` specifies the network interface to listen on (replace `<interface_name>` with your actual interface, like `eth0` or `ens18`).

### Step 4: Test and Monitor Snort IPS

1. **Generate Test Traffic:**
   - To ensure Snort is functioning as an IPS, generate traffic that matches rules you’ve configured to drop or reject. For example, try pinging the instance or accessing a service you know should be blocked.

2. **Monitor Alerts and Actions:**
   - Monitor Snort’s output to ensure it is detecting and preventing malicious traffic as expected. Alerts should appear in the console if you are using `-A console`, or in the log files if configured.

### Step 5: Automate Snort IPS Startup (Optional)

1. **Create a Systemd Service:**
   - If you want Snort to start automatically as an IPS, create a systemd service:
     ```bash
     sudo nano /etc/systemd/system/snort-ips.service
     ```
   - Add the following content:
     ```ini
     [Unit]
     Description=Snort IPS Service
     After=network.target

     [Service]
     ExecStart=/usr/sbin/snort -Q --daq nfq --daq-mode inline -c /etc/snort/snort.conf -i <interface_name>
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