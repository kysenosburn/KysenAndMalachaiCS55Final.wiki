Screenshots showing the services are running 


![Screenshot 2024-08-19 131747](https://github.com/user-attachments/assets/03853eb7-7a07-4373-890c-bfa691df6dc3)




![Screenshot 2024-08-19 132120](https://github.com/user-attachments/assets/374c59d2-1b90-4454-9b21-f5828f44d477)


![Screenshot 2024-08-19 132218](https://github.com/user-attachments/assets/9f54ffd1-671c-4227-8b5d-5d23137b1018)



![Screenshot 2024-08-19 132345](https://github.com/user-attachments/assets/87126dbf-5e1d-458e-8aa8-fe7b35801cf2)



![Screenshot 2024-08-19 132413](https://github.com/user-attachments/assets/8c4ec323-b48c-4867-b9a8-b8aec1d28373)


Screenshot showing successful transfer of data between systems

![Screenshot 2024-08-19 132413](https://github.com/user-attachments/assets/8c4ec323-b48c-4867-b9a8-b8aec1d28373)


* We discovered that to transfer data between two ec2 instances, we need to have the private key of the receiving instance. So, each server will need to store the private key (which all servers share)

Screenshots showing validation/proper authentication

<img width="1512" alt="File transfer SS" src="https://github.com/user-attachments/assets/7f7a9a6b-d135-489e-a5f2-b5ef635a443a">

_Figure 5.1 - Successful transfer of data (the “kysenandmalachaico_secretRecipe” file) between our Web Server and Data Server (the code used to do this is highlighted in the figure)_



<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")

The only authentication involved in our project is used when someone attempts to SSH into the servers. The only people with access to the SSH key will be the employees of our company that need to access the servers. 