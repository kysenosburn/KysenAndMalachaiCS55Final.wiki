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

### **3. Install Dependencies**

**Instructions:**

- Update your package lists and install the required dependencies:
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential libpcap-dev libpcre3-dev libdumbnet-dev bison flex zlib1g-dev libluajit-5.1-dev libssl-dev
  ```

**Screenshots to Take:**

- Screenshot of the terminal showing the successful installation of dependencies.

### **4. Install Snort**

**Instructions:**

- Download and extract the latest Snort tarball:
  ```bash
  wget https://www.snort.org/downloads/snort/snort-2.9.x.x.tar.gz
  tar -xzvf snort-2.9.x.x.tar.gz
  cd snort-2.9.x.x
  ```
- Compile and install Snort:
  ```bash
  ./configure --enable-sourcefire
  make
  sudo make install
  ```

- Verify the installation:
  ```bash
  snort -V
  ```

**Screenshots to Take:**

- Screenshot of the Snort version output after running `snort -V`.

### **5. Configure Snort**

**Instructions:**

- Create necessary directories and configuration files:
  ```bash
  sudo mkdir /etc/snort
  sudo mkdir /etc/snort/rules
  sudo mkdir /etc/snort/preproc_rules
  sudo mkdir /var/log/snort
  sudo touch /etc/snort/rules/local.rules
  sudo touch /etc/snort/snort.conf
  ```

- Download Snort rule sets or create custom rules:
  - Add the rule paths in your `snort.conf` file.

- Edit the `snort.conf` file to enable inline mode (IPS):
  ```bash
  config policy_mode:inline
  ```

**Screenshots to Take:**

- Screenshot of the terminal after creating directories.
- Screenshot of the `snort.conf` file showing the inline mode configuration.

### **6. Run Snort in IPS Mode**

**Instructions:**

- Run Snort in IPS mode using:
  ```bash
  sudo snort -Q --daq afpacket -c /etc/snort/snort.conf -i eth0
  ```
  - Replace `eth0` with your network interface.

**Screenshots to Take:**

- Screenshot of the terminal showing Snort running in IPS mode.

### **7. Testing Snort as an IPS**

#### **Step 1: Create a Simple Test Rule**

**Instructions:**

- Edit the local rules file to drop ICMP (ping) traffic:
  ```bash
  sudo nano /etc/snort/rules/local.rules
  ```
  - Add the following rule:
    ```
    drop icmp any any -> any any (msg:"Dropped ICMP Test"; sid:1000001; rev:1;)
    ```

- Restart Snort to apply the rule:
  ```bash
  sudo systemctl restart snort
  ```

**Screenshots to Take:**

- Screenshot of the local rules file with the ICMP drop rule.

#### **Step 2: Test with Ping**

**Instructions:**

- From another machine or terminal, ping the EC2 instance:
  ```bash
  ping your-instance-public-ip
  ```

- The ping should fail, indicating that Snort is dropping the packets.

**Screenshots to Take:**

- Screenshot of the terminal showing the ping attempts failing.
- Screenshot of the Snort log file (`/var/log/snort/alert`) showing the dropped ICMP traffic.

### **8. Set Up Snort to Start at Boot (Optional)**

**Instructions:**

- Create a systemd service for Snort:
  ```bash
  sudo nano /etc/systemd/system/snort.service
  ```

- Add the following content:
  ```ini
  [Unit]
  Description=Snort IDS/IPS
  After=network.target

  [Service]
  ExecStart=/usr/local/bin/snort -Q --daq afpacket -c /etc/snort/snort.conf -i eth0
  ExecReload=/bin/kill -HUP $MAINPID
  KillMode=process
  Restart=on-failure

  [Install]
  WantedBy=multi-user.target
  ```

- Enable and start the service:
  ```bash
  sudo systemctl enable snort
  sudo systemctl start snort
  ```

**Screenshots to Take:**

- Screenshot of the systemd service file content.
- Screenshot of the terminal after starting and enabling the Snort service.

### **9. Monitor and Verify Snort Operation**

**Instructions:**

- Monitor the logs to verify ongoing IPS activity:
  ```bash
  tail -f /var/log/snort/alert
  ```

**Screenshots to Take:**

- Screenshot of the Snort logs showing dropped traffic or any relevant alerts.

By following these steps and capturing the relevant screenshots, you'll have a complete setup guide and visual proof of Snort operating as an IPS on your AWS EC2 instance.