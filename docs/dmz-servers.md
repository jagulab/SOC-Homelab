# DMZ Servers

To broaden the scope of the attack, I added two isolated servers with tools and technologies specifically designed to be targeted. Having these two vulnerable servers configured allows for a wider range of attacks than if we were only dealing with systems or tools specific to a single operating system. In this case, I set up a web server with nginx and DVWA to carry out web attacks and a mail server using Postfix, Dovecot, and Roundcube to create the most realistic experience possible with incidents related to email technology attacks.

## Mail Server

<br>

<p align="center">
  <img src="../images/mailserverlogos.png" width="700"/>
</p>

<br>

- **Postfix**: One of the most used MTA (Mail transfer Agents), it serves the purpose of sending emails through the SMTP protocol. It was chosen due to its reliable documentation and how common it appears in real-life environments.
- **Dovecot**: Handles the POP3 and IMAP protocols, giving email clients access to enter and retrieve messages for the mailbox. It pairs with Postfix because it's one of the most reliable IMAP servers available, which is the standard choice alongside Postfix.
- **Roundcube**: Roundcube is the web-based visual interface to read and send emails from the browser. It gives a realistic email experience and it's easy to integrate with Postfix and Dovecot.
- **MySQL**: Mail user and credentials database as well as roundcube configuration. Using virtual users is more scalable and a closer approach to real life.

<br>

## VM Specs

<br>

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Ubuntu Server 22.04 LTS | 10.10.20.110 | 2GB | 2 | 40GB |

<br>

## Elastic Agent

<br>

Elastic Agent is installed and enrolled into the Linux-Policy, forwarding  event logs to the Fleet Server.

<br>

<p align="center">
  <img src="../images/mailserverhealthy.png" width="1200"/>
</p>

<br>

## Roundcube

<br>

Roundcube is accessible from the LAN `http://10.10.20.110/roundcube`, providing a realistic webmail interface to interact with the mail server.

<br>

<p align="center">
  <img src="../images/roundcubeweb.png" width="1000"/>
</p>

<br>

### Use case scenario 

<br>

A simple phishing page has been setup on the Kali machine at `http://10.10.10.140/recovery` simulating a credential harvesting attack targeting a specific user. The page is intended to mimic a corporate account recovery portal and can be launched with a simple Python HTTP server.

A compromised Windows client could send a simple mail through powershell with the following command:

<br>

```powershell
Send-MailMessage -From "admin@homelab.local" -To "mailuser@mail.homelab.local" -Subject "Urgent: Reset your password" -Body "<a href='http://10.10.10.140/recovery/'>Click here to reset your password</a>" -SmtpServer "10.10.20.110" -Port 25 -BodyAsHtml
```

<br>

And if everything works correctly, the target user should see something like this:

<br>

<p align="center">
  <img src="../images/resetmail.png" width="900"/>
</p>

<br>

Upon clicking the link he would be sent to a fake credential stealing website, where the attacking agent would be waiting for credential inputs.

<br>

<p align="center">
  <img src="../images/phishingweb.png" width="900"/>
</p>

<br>

# Web server

<br>

<p align="center">
  <img src="../images/webserverlogos.png" width="700"/>
</p>

<br>

- **Nginx**: widely used web server, low resource consumption and good performance. It was chosen over apache because it's faster and lighter.
- **DVWA (Damn Vulnerable Web Application)**: the name speaks for itself. A PHP/MySQL web application deliberately designed to be vulnerable. Perfect for practicing web attack techniques.
- **MySQL**: Handles the DVWA database, storing user credentials and application data that can be targeted.
- **PHP**: language that DVWA runs on, required for it to work.

<br>

## VM Specs

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Ubuntu Server 22.04 LTS | 10.10.20.120 | 2GB | 2 | 40GB |

<br>

## Elastic Agent

<br>

Elastic Agent is installed and enrolled into the Linux-Policy, forwarding  event logs to the Fleet Server.

<br>

<p align="center">
  <img src="../images/webserverhealthy.png" width="1200"/>
</p>

<br>

## DVWA

<br>

Roundcube is accessible from the LAN `http://10.10.20.120/login.php`

<br>

<p align="center">
  <img src="../images/dvwa.png" width="600"/>
</p>

<br>

### Use case scenario 

To demonstrate the vulnerability, a SQL Injection attack was performed from the Kali machine using sqlmap against the DVWA SQL Injection module with security set to Low.

<br>

<p align="center">
  <img src="../images/dvwalow.png" width="300"/>
</p>

<br>


```bash
sqlmap -u "http://10.10.20.120/vulnerabilities/sqli/?id=1&Submit=Submit" --cookie="PHPSESSID=SessionCookie; security=low" --dbs
```



The output confirms successful SQL Injection, enumerating the available databases.

<br>

<p align="center">
  <img src="../images/sqlmapinjection.png" width="500"/>
</p>

<br>




