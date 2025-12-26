---
title: "LinkVortex"
seoTitle: "LinkVortex HTB Box Tutorial"
seoDescription: "Penetration test finds critical flaws in linkvortex.htb, leading to complete system compromise. Findings and remediation steps provided"
datePublished: Sat May 17 2025 07:15:06 GMT+0000 (Coordinated Universal Time)
cuid: cmarw79j1000l08l4d9nbh8u9
slug: linkvortex
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1747465951776/e011cf05-b765-4a17-b62c-7ba63a6e0660.jpeg
ogImage: https://cdn.hashnode.com/res/hashnode/image/upload/v1747466039021/6fd5fb95-9bfb-4357-8b1d-75ebfc1b74ec.jpeg
tags: hacking, ctf, hackthebox, hack-the-box, capturetheflag, linkvortex

---

## Executive Summary

This penetration test was conducted on the domain linkvortex.htb to identify vulnerabilities and assess its security posture. The assessment revealed several critical security flaws, including Arbitrary File Read (CVE-2023-40028), exposed sensitive credentials, and misconfigurations that led to full system compromise.

### Key Findings:

• Directory Enumeration revealing hidden files

• Subdomain Enumeration leading to sensitive endpoints

• Misconfigured Git Repository leaking source code

• Arbitrary File Read (CVE-2023-40028) in Ghost CMS version &lt;5.59.1

• Exposed Credentials in configuration files and test scripts

• Root Access Obtained via SSH Compromise • Privilege Escalation via Symbolic Links

### Methodology

1. Reconnaissance – Gathering subdomains, open ports, and service banners.
    
2. Scanning & Enumeration – Using tools like nmap, ffuf, dirsearch.
    
3. Exploitation – Utilizing discovered vulnerabilities to gain access.
    
4. Privilege Escalation – Attempting to escalate access to root.
    
5. Post-Exploitation & Reporting – Documenting findings and remediation steps.
    

## Walkthrough :

### Reconnaissance

nmap scan on IP:10.10.11.47 revealing open ports (22 - SSH, 80 - HTTP) and service versions. This provides an overview of exposed services that could be exploited.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464373050/2bc9e0b9-e0b4-4631-84f3-5e328511e0ed.png align="center")

During an Nmap scan, I detected an HTTP service. Upon entering the IP address in a browser, I identified the domain linkvorex.htb, which hosted a web page.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464391903/6a3d195e-0a35-4f8d-ab10-11226786839e.png align="center")

## Scanning & Enumeration

The initial **dirsearch** scan identified accessible directories, revealing potential entry points and exposed files that could contain sensitive information or lead to further enumeration.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464432291/5302cafd-c81e-4ea0-97ae-4808ec830a14.png align="center")

**robots.txt** file disclosing hidden paths (/ghost/, /email/, /p/), which could reveal sensitive endpoints.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464454904/e388dbc0-7c18-48f4-9440-3b4c553ff0e0.png align="center")

The **/ghost/** endpoint and found a login page for Ghost CMS, a popular open-source content management system designed for publishing and managing blogs

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464474855/1a3a0be1-1894-4245-b375-d62aa766d720.png align="center")

The **FFUF** tool discovered subdomains, potentially expanding the attack surface by revealing additional applications, services, or entry points for further enumeration and exploitation.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464494458/b54a57e2-2614-40e4-b4a3-e4f9265f09ba.png align="center")

The **FFUF** tool identified a subdomain named **dev** The **dev** subdomain didn’t reveal anything useful, so we performed a **dirsearch** scan on it to identify accessible directories and potential entry points. A dirsearch scan on **dev.linkvorex.htb** revealed a **.git/** repository, which could contain sensitive source code, commit history, or configuration files

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464549474/9daa2665-363f-4d51-9566-7a7c7302307d.png align="center")

The **.git/** repository is vulnerable to unauthorized access and potential source code leakage. To exploit this, we used the **GitHack** tool to extract repository files and analyze the commit history for sensitive information

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464577949/78eb6046-1289-4118-85bf-71ff1bbd6a4e.png align="center")

The **GitHack tool** extracted two files: **Dockerfile.ghost** and **authentication.test.js**. The **Dockerfile** might reveal configuration details, while the **authentication.test.js** file could contain credentials, API keys, or authentication logic for further exploitation.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464623719/db36ea02-9e03-49c2-8568-78b3039cda8c.png align="center")

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464630963/e70d5b83-f1c5-4c8c-bdbd-4ac9e7678244.png align="center")

The **authentication.test.js** script exposed the admin password**(OctopiFociPilfer45**), which could be used to attempt logging into the **Ghost CMS** admin panel.

We attempted to log in to the **Ghost CMS** admin panel using the guessed email **admin@linkvorex.htb** and the leaked password **OctopiFociPilfer45**, and it worked

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464725350/35655acf-fc34-4f73-a269-b6a5c82ae335.png align="center")

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464733371/8c5a8252-1037-4a3d-8bca-1f4d7eb442d3.png align="center")

After logging in, we identified that the **Ghost CMS** version in use is **5.58**, which is outdated and may have known vulnerabilities that can be exploited.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464756607/470ebf0a-2848-4eea-b952-f2dd7ed57e9f.png align="center")

## Exploitation

After researching online, we discovered that Ghost CMS 5.58 has a known **Arbitrary File Read vulnerability**. This vulnerability allows an attacker to read arbitrary files on the server, potentially exposing sensitive information such as configuration files, credentials, and system data.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464787747/80ed29d8-688c-44d2-953c-f04838ea979b.png align="center")

Found an exploit for this vulnerability

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464808253/e04fe8f3-8068-43b8-b5b2-51aa7316c9df.png align="center")

We examined the Dockerfile.ghost extracted earlier and found the line: COPY config.production.json /var/lib/ghost/config.production.json This indicates that the config.production.json file is stored in /var/lib/ghost/, making it a valuable target for the **CVE-2023-40028** exploit to retrieve sensitive configuration details.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464867744/44df2fdd-0414-4fac-aa6f-2802a6e495fa.png align="center")

We executed the CVE-2023-40028 exploit to read **/var/lib/ghost/config.production.json**, successfully extracting its contents

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464903408/f5514404-7058-4dde-9b15-371a20fa72b9.png align="center")

From the extracted **config.production.json**, we found a likely email and password combination that could be used for SSH access, potentially allowing us to gain a foothold on the server.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747464920919/3da0f0d4-6a33-4f58-ba7d-900283441705.png align="center")

Using the extracted credentials, we successfully logged into the server via SSH as the user **bob**, gaining initial access to the system.

After listing the contents of Bob’s home directory, we discovered user.txt—our first **user flag**!!!!!

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747465242427/b71b53c7-6f6b-4e50-ba2c-f597f987caae.png align="center")

With initial access secured as bob, the next step is to escalate privileges and gain higher-level access, potentially leading to root control of the system.

## Privilege Escalation

The sudo privileges of the current user (sudo -l) output reveals that bob can run the script /opt/ghost/clean\_[symlink.sh](http://symlink.sh) with NOPASSWD using /usr/bin/bash and a wildcard for .png files. This suggests a potential privilege escalation path.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747465308995/e79a187d-f366-41a9-a019-05a23da44f3e.png align="center")

We examined the contents of **clean\_**[**symlink.sh**](http://symlink.sh) using the cat command to analyze its functionality and identify potential vulnerabilities for privilege escalation.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747465338362/1c4dce4c-5b88-4998-8ece-755d5d3c384b.png align="center")

The clean\_[symlink.sh](http://symlink.sh) script moves symbolic links pointing to non-critical files into a quarantine directory (/var/quarantined/). However, it explicitly prevents links targeting /etc/ or /root/ directories.

### **Potential Exploitation:**

• Since we can run this script with sudo (without a password), we might be able to manipulate symbolic links to read privileged files indirectly.

• The script moves the linked file to /var/quarantined/ and then attempts to read it if CHECK\_CONTENT=true.

• If we can create a symbolic link that bypasses the filter or leads to a sensitive file in another way, we may escalate privileges or extract valuable information.

**Privilege Escalation Strategy:**

1. Create a symbolic link (file1.png) pointing to /root/root.txt (restricted file).
    
2. Create a second symbolic link (file2.png) pointing to file1.png to bypass the script’s filtering.
    
3. Set CHECK\_CONTENT=true, ensuring the script attempts to read the quarantined file.
    
4. Run the script, triggering it to move and read file1.png (which actually points to /root/root.txt).
    
5. Gain access to the root flag
    

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747465442581/fbedd75f-c7f0-4acd-977e-ebf48e51ae47.png align="center")

### Ran the script with sudo:

• The script moved file2.png to the quarantine directory.

• Since file2.png was a symlink to file1.png, and file1.png pointed to /root/root.txt, the script displayed the root flag.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1747465532870/144028c7-1322-44e8-b012-6429fdb241f2.png align="center")

## **Final Assessment:**

o This penetration test revealed multiple critical security flaws, ultimately leading to full system compromise. The combination of exposed repositories, outdated software, weak sudo configurations, and poor credential management allowed an attacker to escalate privileges to root.

o To mitigate future risks, immediate action should be taken to:

o Patch the vulnerabilities,

o Enforce secure coding practices,

o Harden system configurations,

o Implement continuous security monitoring.

o Without these improvements, the system remains highly vulnerable to exploitation.