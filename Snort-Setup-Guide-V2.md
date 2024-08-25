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

To enable decoder and inspector alerts (malicious traffic identified by Snort, not the rules owing to the rules' more complicated structure), and to notify the ips module where our rules file will be (due to the rules' more complex format), edit the snort.lua file:

sudo vi /usr/local/etc/snort/snort.lua

Look for the ips section on line 182, which is labeled ips and uncomment enable_builtin_rules=true (remove the preceding two dashes) and enable our local rules:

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

To verify the configuration of the Snort file, run the next command.

snort -c /usr/local/etc/snort/snort.lua

Run the Snort using the next command:

sudo snort -c /usr/local/etc/snort/snort.lua -i ens18 -A alert_fast -s 65535 -k none

When you ping the Ubuntu Snort interface from another computer, the alarms should be rewritten to the console.

To download and install the Snort Community rules, run the following command

sudo su
cd /usr/local/etc/rules && wget https://www.snort.org/downloads/community/snort3-community-rules.tar.gz
tar xzf snort3-community-rules.tar.gz


To view the files, run the following command:

ls -l snort3-community-rules

You should see similar to the below:

-rw-r--r-- 1 1210 root 7834 Aug 17 20:32 AUTHORS
-rw-r--r-- 1 1210 root 15127 Aug 17 20:32 LICENSE
-rw-r--r-- 1 1210 root 492722 Aug 17 20:32 sid-msg.map
-rw-r--r-- 1 1210 root 1797899 Aug 17 20:32 snort3-community.rules
-rw-r--r-- 1 1210 root 21084 Aug 17 20:32 VRT-License.txt

Edit the snort configuration file /usr/local/etc/snort/snort.lua with your favorite editor, like vi or nano.

vi /usr/local/etc/snort/snort.lua

Set the HOME_NET and EXTERNAL_NET environment variables. HOME_NET must be set to the networks that will be protected by Snort, such as the [WAN](https://www.zenarmor.com/docs/network-basics/what-is-wan) IP address of your Ubuntu server, or the [LAN](https://www.zenarmor.com/docs/network-basics/what-is-lan) network(subnets) behind the Ubuntu server. We will set this to the IP address of the Snort 3 ens18 interface, 192.168.0.29/32 in our example. The EXTERNAL_NET is any network except our HOME_NET.

Go to ips block at line 182 and update the file as given below:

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

Save and exit the configuration file.

Validate the configuration changes by running the following command:

snort -c /usr/local/etc/snort/snort.lua

tip
Additionally, you may register on the Snort website. Registering enables you to obtain the Registered user rules using their Oink code. To obtain and install the Registered Snort rules you may follow the steps given below:

Subscribe to the Snort website via https://snort.org/users/sign_up.

Login to your Sort account and obtain the Oink code by navigating to the Oink code menu.

Obtaining Snort Oinkcode Figure 1. Obtaining Snort Oinkcode

Click the Downloads link on the top navigation bar.

Downloading Registered Snort V3.0 rule Figure 2. Downloading Registered Snort V3.0 rule

Scroll down to the Rules and copy the link address of the latest Registered Snort V3.0 rule set, such as snortrules-snapshot-31350.tar.gz.

To download the latest ruleset you may either run the next command(do not forget to replace the oinkcode pattern with your own code) or click on the latest Registered Snort V3.0 rule set in the download page then copy the file to your server:

wget https://www.snort.org/downloads/registered/snortrules-snapshot-31350.tar.gz?oinkcode=oinkcode -O snortrules-snapshot-31350.tar.gz


To extract the registered rules run the following command:

sudo tar -xvf ~/snortrules-snapshot-31350.tar.gz -C /usr/local/etc/rules/

View the registered rules by running the following command:

ls /usr/local/etc/rules/so_rules/

You should see the similar output below:

browser-chrome.rules file-executable.rules file-office.rules malware-cnc.rules os-windows.rules protocol-other.rules rulestates-balanced-ips.states server-iis.rules server-webapp.rules
browser-ie.rules file-flash.rules file-other.rules malware-other.rules policy-other.rules protocol-scada.rules rulestates-connectivity-ips.states server-mail.rules src
browser-other.rules file-image.rules file-pdf.rules netbios.rules policy-social.rules protocol-snmp.rules rulestates-max-detect-ips.states server-mysql.rules
browser-webkit.rules file-java.rules includes.rules os-linux.rules precompiled protocol-tftp.rules rulestates-no-rules-active.states server-oracle.rules
exploit-kit.rules file-multimedia.rules indicator-shellcode.rules os-other.rules protocol-dns.rules protocol-voip.rules rulestates-security-ips.states server-other.rules


The rule sets for registered users provide a substantial quantity of predefined detection rules that are helpful. If you have already tested Snort with the community rules, you may enable additional registered rules and then validate the configuration changes.