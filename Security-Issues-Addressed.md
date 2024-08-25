[Table of Contents](https://github.com/kysenosburn/KysenAndMalachaiCS55Final/wiki/Table-of-Contents)

Our solution is built to tackle DDoS attacks as well as other common cybersecurity exploits such as SQL injections, cross-site scripting, unwanted access, web shells, and Man-in-the-Middle attacks.

  For some additional context, find explanations and short examples of the exploits listed below:

  - **DDoS Attacks:**  
    Attempts to overwhelm a target system with an excessive inflow of data packets and web traffic from multiple sources, resulting in the system’s operations being slowed or the system being rendered completely unusable. This can be coupled with amplification (small queries crafted to prompt large responses from systems) to have an even more devastating impact on target systems.

    **Example:** An attacker could deploy a botnet, which consists of a network of infected computers, to send a massive volume of HTTP requests to a web server, exhausting its resources and making the website unavailable to legitimate users.

  - **SQL Injections:**  
    A code injection technique that exploits a security vulnerability within the database layer of an application or system. These vulnerabilities are exploited by inserting malicious SQL code into application queries to manipulate or retrieve data from the database.

    **Example:** An attacker inputs `' OR '1'='1` into a login form's username field, potentially bypassing authentication and gaining unauthorized access to user accounts.

  - **Cross-Site Scripting:**  
    Injecting malicious JavaScript or HTML code into web pages, which, when viewed by other users, allows attackers to steal sensitive information or perform actions on behalf of the victim. Flaws that allow these attacks to succeed can occur anywhere a web application uses input from a user within the output it generates without validating or encoding it.

    **Example:** An attacker posts a comment containing malicious JavaScript code on a forum. When other users view the comment, the script executes in their browsers, potentially stealing their session cookies.

  - **Web Shell Attacks:**  
    Uploading and executing malicious scripts on a web server to create a backdoor for remote access. Web shells are typically uploaded through vulnerabilities in web applications, such as improper file upload controls or misconfigurations within the server’s security. These attacks often act as a gateway for other malicious activities, like data theft and server hijacking.

    **Example:** An attacker might exploit a vulnerability in a web application that allows file uploads, like an image upload feature on a blog. Instead of uploading a legitimate image file, the attacker uploads a PHP file disguised as an image. If the server is configured to execute PHP code and does not properly validate or sanitize the uploaded image, the attacker will be able to execute the web shell by accessing the file via a browser.

  - **Man-in-the-Middle Attacks:**  
    These occur when an attacker intercepts communications between two parties who are attempting to directly communicate with each other. The attacker could potentially eavesdrop on or even alter the data being exchanged between the two parties.

    **Example:** An attacker sets up a fake Wi-Fi hotspot in a public place. If a user connects to it and tries to access a website for an online transaction, the attacker could capture sensitive information, such as credit card details and login credentials. They could potentially even alter the communication between the victim and website to change something like the payment details of the intercepted transaction.
```