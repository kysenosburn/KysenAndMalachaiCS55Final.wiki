# Secure Web Infrastructure for kysenandmalachaico Company


## Setting up Virtual Private Cloud (VPC)

To begin setting up a VPC, log in to your AWS console, then navigate to the VPC console and click on “Create VPC”. 

From there: 



* Select if you want to create a VPC only or a VPC and additional resources 
* Add name tags if you want (will be auto generated based on an initial value you provide)
* Determine the starting IP and the size of your VPC using CIDR notation.
* Determine if you want anywhere from 1 to 3 availability zones and choose which availability zones those will be 
* Determine if you want 0 or 2 public subnets 
* Determine if you want 0, 2, or 4 private subnets 
* Determine if you want 0 NAT Gateways, a single gateway for all availability zones, or a gateway per availability zone 
* Choose if you want or don’t want an S3 gateway for your VPC’s endpoint 
* Choose if you want to enable or disable DNS hostnames and DNS Resolution 
* (Optional) Add tags 

Click on “Create VPC” when you’re done with the configuration process

**Our VPC setup **

For our system, we created a VPC with the “VPC and more” option enabled and with the default configuration settings 


## Setting up EC2 Server Instances

You will create four types of EC2 servers: web servers, user data storage servers, user request processing servers, and security servers. 

First, to set up a web server, access your AWS account and navigate to the EC2 Dashboard. Launch an instance. It may be helpful to give it a name that identifies it as the web server.  Select Amazon Linux as your AMI (Fig. 1.1), as we will be utilizing the LAMP stack to create our web server. 



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


_Fig. 1.1_

You will need to ensure that your EC2 instances are connected to the VPC that you created in the last section. To do this, locate the **Network settings** section and click “edit” in the top right corner (Fig. 1.2)



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")


_Fig. 1.2_

Under the “Network” header, there will be a drop-down box that you can use to specify your VPC and subnet.

You will need to select a key-pair to be able to log in to the instance. Use your existing key-pair, or make a new one dedicated to this web infrastructure. 

Since this instance will be used as your web server, ensure that you allow HTTP and HTTPS traffic, as shown in Fig. 1.3



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")


_Fig 1.3_

If you have a trusted security group that you have used in the past, use that. Otherwise, create a new security group. 

Launch this instance. Later on, you will configure this to be your web server. 

Your backend servers will also use the Amazon Linux AMI and the VPC that you created. You can use the same key-pair you used to set up your web server. Your backend servers will not be accepting web traffic, so they will use a different security group. Create a new security group, as you did with the web server, but do not allow HTTP and HTTPS traffic. Allow SSH traffic from anywhere. Alternatively, you can use a security group you have used in the past that only allows SSH traffic.

Our paradigm defines three types of backend servers: one to store user data, one to process user requests, and one to handle security operations. Depending on the needs of your site, you can create multiple instances of each type. For a basic setup, we will only create one of each type. You should now have one Linux instance ready to be used as the web server and three Linux instances ready to be used for backend operations. 


## Setting up Elastic Load Balancer (ELB)

In your EC2 Dashboard, there is a list of settings on the leftmost side of the screen. Click on the setting titled Load Balancers, shown in Fig. 2.1



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")


_Fig. 2.1_

From here, there will be an orange button in the top right labeled “Create Load Balancer”. Click this button and you will be presented with the option to select your load balancer type. The options are “Application Load Balancer”, “Network Load Balancer”, and “Gateway Load Balancer”. Because you will be expecting HTTP and HTTPS traffic, select the Create button under the “Application Load Balancer” option. You should now be seeing a screen similar to Fig. 2.2. 



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")


_Fig. 2.2_

In the **Network Mapping **section, you will need to select two Availability Zones. Unless you are subject to laws governing the physical location of your data, you can choose your Availability Zones arbitrarily. 

In the **Security Groups **section, select a security group that you are comfortable with using. For a simple setup, select the default option. 

In the section titled **Listeners and routing**, you must select a target group. Select the option to create a target group. You should now see a screen similar to Fig. 2.3



<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")


_Fig. 2.3_

Select Instances as your target type, as your target group will include the EC2 instances created in the last section. Name your target group and leave all other fields on this screen as their default values. Upon selecting Next, you will be taken to a screen displaying your EC2 instances. Select the EC2 instances you created in the last section, as shown in Fig. 2.4



<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")


_Fig. 2.4_

Then, select “Include as pending below”. This should bring those instances down to the “Review targets” section, where you can select “Create target group”. 

Now that your target group is created, return to the Application Load Balancer creation page. Select this target group in the **Listeners and routing **section. 

Scrolling down, you will see an option to integrate AWS Web Application Firewall. Enable this for extra security in your web infrastructure. Finally, click “Create load balancer” at the bottom of the page. 


## Setting up S3 Buckets

**General Setup for S3:  **

To create S3 buckets, login to your AWS console. Then from home, navigate to the S3 page under “services”. Click on “Create Bucket”. 

From here, you’ll have the option to make the bucket General purpose or Directory (General purpose Buckets offer a flat storage hierarchy while Directory Buckets organize data into directories, similar to a traditional file system. This structure is beneficial for applications that require complex data organization) 

You’ll also be prompted to provide a name for your bucket 

Select whether or not you want to limit access to the bucket to only you or if you want allowed other users which are specified via ACLs (Access Control Lists) 

From there: 



* Select the level of public access you want to block for your bucket, choose to enable or disable bucket versioning (preserving previous versions of that bucket and its contents) 
* Add any tags to the bucket
* Choose the encryption type you want to use from SSE-S3, SSE-KMS, or DSSE-KMS
* Opt in or out of using a key for your bucket
* Opt in or out of using object lock (a write-once-read-many (WORM) model to help you prevent objects from being deleted or overwritten for a fixed amount of time or indefinitely; note this only works for buckets with versioning enabled) for your bucket

Once the settings are to your liking, click on “Create Bucket” again to finish.

**S3 Bucket for user data **

For our S3 bucket made for storing user data, we used the default settings and permissions 

**S3 Bucket for website content**

For our S3 bucket made for storing website content, we also used the default settings and permissions 

**General Setup for S3 Glacier:  **

To set up S3 Glacier, login to your AWS console and navigate to the S3 Glacier page under “services”. From there, click on “Create vault”. You’ll then be prompted to name your Glacier and can enable or disable notifications for when events such as archive or inventory retrievals are completed. 

Once the settings are to your liking, click on “Create vault” again to finish.

**S3 Glacier Storage for archived data**

For our S3 Glacier Storage for archived data, we used the default settings 

**General Lifecycle Rule Setup (transferring old data from S3 Buckets to Glaciers)**



* Log in to the AWS Management Console.
* Navigate to the Amazon S3 service.
* Select the bucket where you want to set up the lifecycle policy.
* Click on the “Management” tab within your selected bucket.
* Click on “Create lifecycle rule”.
* Enter a Rule name like "Transition to Glacier"
* Define the Rule Scope (limit to a single object or multiple objects within the bucket)
* Choose if you want to filter for a specific prefix or tag to target particular objects.
* Under Lifecycle rule actions, select Transition current versions of objects between storage classes.
* Choose Transition to Glacier as the storage class.
* Specify the number of days after object creation until it will transition (ie "30" for a 30-day transition).
* Click “Create rule” to activate your new lifecycle policy.

**Our Lifecycle Rule Setup: **

For our Lifecycle Rule Setup, we followed the general guidelines provided above and opted to name our Lifecycle Rule as “S3 Transfer Rule” and set our transition period to 30 days


## Setting up Cloudfront

To set up Cloudfront, login to your AWS console and navigate to the “Cloudfront” page under “services”. From there, click on “Create distribution”. 

From there: 



* Choose your origin domain (choose either an AWS origin, or enter the name of your own origin domain)
* (Optional: Origin Path) Enter a URL path to append to the origin domain name for origin requests.
* Enter a name for your origin 
* (Optional) add a custom header to your origin 
* Choose whether or not to enable “Origin Shield”
* Setup your default cache behavior 
* (Optional) Setup Function associations 
* Choose whether or not to enable a Web Application Firewall (WAF)
* Choose which edge locations to use 
* (Optional) add an alternate domain name 
* (Optional) add a custom SSL Certificate
* Choose which versions of HTTP to support (HTTP/2 and or HTTP/3)
* (Optional) select a default root object 
* Turn standard logging ( logs of viewer requests delivered to an Amazon S3 bucket) On or Off
* Turn IPv6 On or Off
* (Optional) add a description 

**How we recommend using Cloudfront for an enterprise system:**

For our system, we would set up Cloudfront using mostly the default settings, with the only changes being that we enabled the Origin Shield and enabled the WAF (enable security protection toggle) and also toggled monitor mode as on



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")


_Fig 3.1 - Enabling the Origin Shield_



<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")


_Fig 3.2 - Enabling the Web Application Firewall (WAF); Enabling security protections during Cloudfront setup _

We are not able to integrate CloudFront into our project as we do not have the right permissions in our learner account, but we found it useful to notionally integrate it, as we are designing for a company that would have access to this resource. 

TODO

Screenshots showing the services are running 



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")




<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image11.png "image_tooltip")




<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image12.png "image_tooltip")




<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image13.png "image_tooltip")




<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image14.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image14.png "image_tooltip")


Screenshot showing successful transfer of data between systems



* We discovered that to transfer data between two ec2 instances, we need to have the private key of the receiving instance. So, each server will need to store the private key (which all servers share)

Screenshots showing validation/proper authentication



<p id="gdcalert15" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image15.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert16">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image15.png "image_tooltip")


_Figure 5.1 - Successful transfer of data (the “kysenandmalachaico_secretRecipe” file) between our Web Server and Data Server (the code used to do this is highlighted in the figure)_



<p id="gdcalert16" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image16.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert17">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image16.png "image_tooltip")


(not very relevant to our project)