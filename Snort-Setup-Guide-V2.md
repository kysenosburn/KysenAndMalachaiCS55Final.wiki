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

## Prerequisites: 

 **Switch to Snort Directory:**
   - Ensure you are in the Snort configuration directory:
     ```bash
     cd /etc/snort
     ```
To download the default configuration files for Snort directly from your terminal, you can follow these steps:

### Identify Your Snort Version

1. **Check the Installed Snort Version:**
   - First, find out which version of Snort is installed on your system:
     ```bash
     snort -V
     ```
   - This will output the version number, which you will need to download the correct configuration files.

### Download the Default Configuration Files

1. **Download Configuration Files from the Snort Website:**
   - Visit the Snort website using `wget` or `curl` to download the configuration files. You'll need to know the correct URL for your Snort version.
   - For Snort 2.x:
     ```bash
     wget https://www.snort.org/downloads/snort/snort-2.9.x.x.tar.gz
     ```
   - For Snort 3.x:
     ```bash
     wget https://www.snort.org/downloads/snort/snort-3.x.x.tar.gz
     ```
   - Replace `x.x.x` with your specific Snort version.

2. **Extract the Configuration Files:**
   - Once the tarball is downloaded, extract it to access the configuration files:
     ```bash
     tar -xzf snort-2.9.x.x.tar.gz
     ```
   - Navigate to the extracted directory:
     ```bash
     cd snort-2.9.x.x/etc/
     ```

3. **Copy the Configuration Files:**
   - Copy the necessary configuration files to the appropriate directory, such as `/usr/local/etc/snort/`:
     ```bash
     sudo mkdir -p /usr/local/etc/snort
     sudo cp * /usr/local/etc/snort/
     ```

### Verify and Edit the Configuration Files

1. **Edit the `snort.lua` or `snort.conf` File:**
   - Use a text editor like nano to edit the configuration file as needed:
     ```bash
     sudo nano /usr/local/etc/snort/snort.conf  # or snort.lua for Snort 3.x
     ```

2. **Validate the Configuration:**
   - Once the configuration file is set up, validate the setup with:
     ```bash
     snort -c /usr/local/etc/snort/snort.conf
     ```

By following these steps, you can download, extract, and configure the Snort default configuration files directly from your terminal.

#### **Step 1: Enable Decoder and Inspector Alerts**

1. **Edit the `snort.lua` Configuration File:**
   - Open the `snort.lua` file using nano:
     ```bash
     sudo nano /usr/local/etc/snort/snort.lua
     ```
   - Locate the `ips` section at around line 182. Uncomment the `enable_builtin_rules=true` line and enable your local rules by modifying the `ips` section as follows:
     ```lua
     ips =
     {
         -- use this to enable decoder and inspector alerts
         enable_builtin_rules = true,
         include = RULE_PATH .. "/local.rules",
         -- use include for rules files; be sure to set your path
         -- note that rules files can include other rules files
         -- (see also related path vars at the top of snort_defaults.lua)
         variables = default_variables
     }
     ```

2. **Save and Exit:**
   - After making the changes, save the file and exit nano.

#### **Step 2: Verify Snort Configuration**

1. **Validate the Configuration:**
   - Run the following command to verify that the `snort.lua` configuration is correct:
     ```bash
     snort -c /usr/local/etc/snort/snort.lua
     ```

#### **Step 3: Run Snort in IPS Mode**

1. **Start Snort in IPS Mode:**
   - Use the following command to start Snort as an IPS:
     ```bash
     sudo snort -c /usr/local/etc/snort/snort.lua -i ens18 -A alert_fast -s 65535 -k none
     ```
   - The `-i ens18` specifies the network interface to listen on. Replace `ens18` with your actual interface name if different.

2. **Test the Setup:**
   - Ping the Snort interface from another computer. If everything is set up correctly, Snort should generate alerts, which will be displayed on the console.

#### **Step 4: Download and Install Snort Community Rules**

1. **Download Community Rules:**
   - Run the following commands to download and extract the Snort community rules:
     ```bash
     sudo su
     cd /usr/local/etc/rules && wget https://www.snort.org/downloads/community/snort3-community-rules.tar.gz
     tar xzf snort3-community-rules.tar.gz
     ```

2. **Verify the Downloaded Files:**
   - To verify the downloaded files, run:
     ```bash
     ls -l snort3-community-rules
     ```
   - You should see output similar to:
     ```
     -rw-r--r-- 1 1210 root 7834 Aug 17 20:32 AUTHORS
     -rw-r--r-- 1 1210 root 15127 Aug 17 20:32 LICENSE
     -rw-r--r-- 1 1210 root 492722 Aug 17 20:32 sid-msg.map
     -rw-r--r-- 1 1210 root 1797899 Aug 17 20:32 snort3-community.rules
     -rw-r--r-- 1 1210 root 21084 Aug 17 20:32 VRT-License.txt
     ```

#### **Step 5: Configure Snort to Use Community Rules**

1. **Edit the `snort.lua` Configuration File:**
   - Open the `snort.lua` file again:
     ```bash
     sudo nano /usr/local/etc/snort/snort.lua
     ```
   - Update the `ips` section to include the community rules:
     ```lua
     ips =
     {
         -- use this to enable decoder and inspector alerts
         enable_builtin_rules = true,
         include = RULE_PATH .. "/local.rules",
         include= RULE_PATH .. "/snort3-community-rules/snort3-community.rules"
         -- use include for rules files; be sure to set your path
         -- note that rules files can include other rules files
         -- (see also related path vars at the top of snort_defaults.lua)
         variables = default_variables
     }
     ```

2. **Save and Exit:**
   - Save the file and exit nano.

3. **Validate the Configuration:**
   - Run the following command to ensure the configuration is valid:
     ```bash
     snort -c /usr/local/etc/snort/snort.lua
     ```