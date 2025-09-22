# Nmap

This is my submission for the **Basic Network Reconnaissance using Nmap** task. I am a beginner in cyber security, so I tried to keep everything very simple and easy to understand.

# Objective

The goal of this task was to learn how to:
 - Install and use Nmap on Windows.
 - Scan a network or a safe host to find open ports.
 - Understand what services run on those ports.
 - Write down the risks of leaving ports open.
 - Save the results and upload them to GitHub.

# Tools I used
 - Windows 11 (works on Windows 10 also)
 - Nmap (downloaded from the official site)
 - Npcap (installed automatically with Nmap)

# Steps I followed

 **1. Installed Nmap**

 - I went to the official Nmap website and downloaded the Windows installer.

 - During setup, I also installed Npcap because it is required for scanning on Windows.

**2. Checked if Nmap is working**

       nmap --version
       
**3. Found my IP address (if scanning local network)**

        ipconfig
         
This gave me my IPv4 address (something like 192.168.1.x).

 **4. Scanned a safe test host**
 
Nmap has its own test server called scanme.nmap.org which is safe to scan.

      nmap -sS scanme.nmap.org -oN scanme-basic.txt
      
 **5. Scanned my local network (optional)**

 check open ports on those devices:
 
     nmap -sS 192.168.1.0/24 -oN scan-results.txt
 **6. Service detection**
  
     nmap -sS -sV scanme.nmap.org -oN services.txt

  This showed me which services and versions were running.
  
**Example Findings**

(Example only, your results may look different)

    Host: scanme.nmap.org
    Open Ports:
    - 22/tcp  open   ssh
    - 80/tcp  open   http
    
    Risk: Open SSH and HTTP mean attackers could try to brute force login (SSH) or attack a website (HTTP).  
    
    Fix: Use strong authentication for SSH and keep the web server updated. 
    
**What I learned**

 - An open port means a service is listening and can be connected to.
 - Nmap helps us discover which ports are open and which services are running.
 - Too many open ports = more chances for attackers to exploit.
 - We should only keep the ports open that we actually need.

**Important Notes**

 - I only scanned **safe targets** (my own network and scanme.nmap.org).

 - I did not try to exploit anything, only scanning for practice.

 - Do not scan random websites, it can get you into trouble.

**Interview Questions**

**1. What is an open port?**
A port that is accepting connections (a service is listening).

**2. How does Nmap perform a TCP SYN scan?**
It sends a SYN packet and waits for SYN/ACK (open) or RST (closed).

**3. What risks are associated with open ports?**
Hackers can attack the services running on those ports.

**4. Difference between TCP and UDP scan?**
TCP uses handshake packets, UDP just sends datagrams and waits (less reliable).

**5. How can open ports be secured?**
Close unused ports, use firewalls, patch software, and use strong passwords.

**6. What is a firewall’s role regarding ports?**
It blocks or allows traffic to ports based on rules.

**7. What is a port scan and why do attackers use it?**
A port scan checks which ports are open. Attackers do it to find weaknesses.
