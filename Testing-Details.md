[Table of Contents](https://github.com/kysenosburn/KysenAndMalachaiCS55Final/wiki/Table-of-Contents)

## Screenshots showing that services are running

### VPC
![Screenshot 2024-08-19 131747](https://github.com/user-attachments/assets/03853eb7-7a07-4373-890c-bfa691df6dc3)

### EC2 Instances
![Screenshot 2024-08-19 132120](https://github.com/user-attachments/assets/374c59d2-1b90-4454-9b21-f5828f44d477)

### ELB
![Screenshot 2024-08-19 132218](https://github.com/user-attachments/assets/9f54ffd1-671c-4227-8b5d-5d23137b1018)

### S3 Buckets
![Screenshot 2024-08-19 132345](https://github.com/user-attachments/assets/87126dbf-5e1d-458e-8aa8-fe7b35801cf2)

### S3 Glacier (Vault)
![Screenshot 2024-08-19 132413](https://github.com/user-attachments/assets/8c4ec323-b48c-4867-b9a8-b8aec1d28373)


## Validation/proper authentication


![Screenshot 2024-08-19 133141](https://github.com/user-attachments/assets/d14b8be6-b340-4c64-a0d1-ff38334a596b)

The only authentication involved in our project is used when someone attempts to SSH into the servers. The only people with access to the SSH key will be the employees of our company that need to access the servers. 

## Transferring data 

Successful transfer of data (the “kysenandmalachaico_secretRecipe” file) between our Web Server and Data Server (the code used to do this is highlighted in the figure)

<img width="1512" alt="File transfer SS" src="https://github.com/user-attachments/assets/7f7a9a6b-d135-489e-a5f2-b5ef635a443a">

* Note: We discovered that to transfer data between two ec2 instances, we need to have the private key of the receiving instance. So, each server will need to store the private key (which all servers share)

### Snort IDS Detecting Suspicious Activity 

**Alert for Failed FTP Login**

<img width="399" alt="image" src="https://github.com/user-attachments/assets/d3313285-aa3e-44c5-a0ad-7ca4e7139ad4">

**Alerts from web-attacks.rules**

<img width="397" alt="image" src="https://github.com/user-attachments/assets/9c667b56-9dc6-4b42-91fe-2be4a886cffd">


### Snort IPS Blocking Suspicious Activity
