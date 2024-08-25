### Step 1: Connect to Your Instance via SSH

1. Open a terminal on your local machine.
2. Use the following command to SSH into your instance:
   ```bash
   ssh -i yourkey.pem ec2-user@your-instance-public-ip
   ```
   Replace `yourkey.pem` with your key pair's name and `your-instance-public-ip` with your instance's public IP address.

### Step 2: Install Necessary Services

1. **Install Apache**:
   ```bash
   sudo yum update -y
   sudo yum install httpd -y
   ```
   - Navigate to the default web directory:
     ```bash
     cd /var/www/html
     ```
   - Create and the `index.html` file:
     ```bash
     sudo nano index.html
     ```
     Then manually type the contents of your choice inside the file

   - Start and enable Apache:
     ```bash
     sudo systemctl start httpd
     sudo systemctl enable httpd
     sudo systemctl status httpd
     ```
   - Test connectivity by entering your instance's public IP in a web browser.

<img width="1512" alt="Screenshot 2024-08-25 at 1 14 16 PM" src="https://github.com/user-attachments/assets/cf931c88-862c-4b00-9d88-c97be9a39374">

2. **Install VSFTPD (FTP Service)**:
   ```bash
   sudo yum install vsftpd -y
   sudo systemctl start vsftpd
   sudo systemctl enable vsftpd
   sudo systemctl status vsftpd
   ```

### Step 3: Install Snort

1. **Elevate privileges**:
   ```bash
   sudo -i
   ```
2. **Install Snort**:
   ```bash
   yum install snort -y
   ```
3. **Verify the installation**:
   ```bash
   snort -V
   ```
   - This should display the Snort version.

### Step 4: Configure Snort

1. **Navigate to the Snort directory**:
   ```bash
   cd /etc/snort
   ```
2. **Edit configuration files**:
   - **snort.conf**: Ensure the `ipvar HOME_NET` is set to your subnet’s IPv4 CIDR:
     ```bash
     sudo nano snort.conf
     ```
     Find `ipvar HOME_NET` and set it to your instance’s subnet CIDR (e.g., `172.31.16.0/20`).

   - **classification.config**: Add a custom classification for COSC55 events at the end of the file:
     ```bash
     sudo nano classification.config
     ```
     Add the following line:
     ```bash
     config classification: COSC55-event, COSC55 Test Event,1
     ```

3. **Test the Snort configuration**:
   ```bash
   sudo snort -T -c /etc/snort/snort.conf
   ```

### Step 5: Create Custom Snort Rules

1. **Create a simple ICMP alert rule**:
   - Edit the `local.rules` file:
     ```bash
     sudo nano /etc/snort/rules/local.rules
     ```
   - Add the following rule:
     ```bash
     alert icmp any any -> your-private-ip any (msg:"YourName(s) IDS Server ICMP Test"; sid:1000001; rev:1; classtype:COSC55-event;)
     ```
     Replace `your-private-ip` with your instance's private IP address.

2. **Start Snort in IDS mode**:
   ```bash
   sudo snort -A console -k none -q -c /etc/snort/snort.conf
   ```

3. **Generate ICMP traffic to test the rule**:
   - From another AWS instance, SSH into it and ping your IDS server:
     ```bash
     ping your-private-ip
     ```
   - Observe the alerts in the Snort console.

4. **Generate HTTP and FTP traffic** by creating additional rules in `local.rules` following similar steps and generating traffic using a browser or FTP client.

### Step 6: Install and Configure Snort for IPS Mode

1. **Install Additional Dependencies**:
   Snort requires some additional tools to operate in inline mode. Install them using the following command:
   ```bash
   sudo yum install libpcap libdnet libnfnetlink libnetfilter_queue -y
   ```

2. **Verify NFQUEUE Support**:
   Snort needs support for NFQUEUE (Netfilter Queue) to function in IPS mode. Verify that your Linux kernel has this support:
   ```bash
   sudo modprobe nfnetlink_queue
   sudo modprobe ip_queue
   ```
   These commands load the necessary kernel modules.

3. **Edit Snort Configuration for IPS Mode**:
   - Open the `snort.conf` file:
     ```bash
     sudo nano /etc/snort/snort.conf
     ```
   - Modify the configuration to include `nfq` mode:
     - Find the line with `output alert_fast:` or similar, and modify it to:
       ```bash
       output alert_fast: stdout
       output nfq: queue 0
       ```
   - Set the `ipvar HOME_NET` as before, to match your subnet.

4. **Create IPS Rules**:
   - Open the `local.rules` file:
     ```bash
     sudo nano /etc/snort/rules/local.rules
     ```
   - Add an IPS rule that drops ICMP (ping) traffic:
     ```bash
     drop icmp any any -> $HOME_NET any (msg:"Dropped ICMP request"; sid:1000002; rev:1;)
     ```
   - You can create additional rules for different types of traffic as needed.

### Step 7: Start Snort in IPS Mode

1. **Start Snort with NFQUEUE**:
   - Run Snort in inline mode using the following command:
     ```bash
     sudo snort -Q --daq nfq --daq-var queue=0 -c /etc/snort/snort.conf -l /var/log/snort
     ```
   - The `-Q` flag tells Snort to run in inline mode, `--daq nfq` specifies the Data Acquisition (DAQ) module to use, and `--daq-var queue=0` points to the queue you configured.

### Step 8: Test Snort in IPS Mode

1. **Generate Test Traffic**:
   - From another AWS instance or your local machine, try to ping your IDS/IPS server:
     ```bash
     ping your-private-ip
     ```
   - The ICMP requests should be dropped, and you should see the corresponding message in the Snort logs or console output.

2. **Check Snort Logs**:
   - Navigate to the Snort log directory to review the logs:
     ```bash
     cd /var/log/snort
     ls -l
     ```
   - Open the latest log file to verify that the ICMP traffic was dropped according to your rule:
     ```bash
     sudo cat snort.log.XXXXXXX
     ```

3. **Test HTTP Traffic (Optional)**:
   - Create a similar drop rule for HTTP traffic in your `local.rules`:
     ```bash
     drop tcp any any -> $HOME_NET 80 (msg:"Dropped HTTP request"; sid:1000003; rev:1;)
     ```
   - Test by accessing your server's public IP via a web browser. The connection should be blocked.

### Step 9: Additional Configuration and Tuning (Optional)

1. **Fine-tune Rules**:
   - You can adjust and create new rules based on your specific security needs. For example, you can drop traffic based on certain content, bad login attempts, or suspicious file uploads.

2. **Enable Logging for Dropped Packets**:
   - To better monitor dropped packets, ensure logging is enabled in the Snort configuration for each rule.

3. **Automate Snort Startup**:
   - To ensure Snort starts in IPS mode upon server reboot, you can create a systemd service file or add a startup script.

### Documentation and Screenshots (Delete this later)

   - Take screenshots of terminal showing Snort blocking traffic, the configuration files, and any logs generated.
   - Organize the screenshots and document your steps for future reference or submission.