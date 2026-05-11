# WEEK7

<h1> Question 1: Analyse packet1.pcap and find the flag.</h1>

<img width="799" height="547" alt="image" src="https://github.com/user-attachments/assets/7c3ed2bc-b45b-46fa-9f2c-ca40b071664a" />

ICMP FILTER ON LINE 37 PATTERN IS DIFFERENT

<img width="720" height="357" alt="image" src="https://github.com/user-attachments/assets/49956091-d484-45df-a4c9-1685007a6a84" />

WE SEE A WEIRD PATTERN STRING AND WE CAN TRY TO USE CYBERCHEF
<img width="834" height="403" alt="image" src="https://github.com/user-attachments/assets/ba6785ed-6d99-494d-8ae2-7ab98b403821" />

Among all the base encoding methods tested, Base64 gave the most meaningful decoded output. Based on that, I concluded it was the correct answer.
The flag is SUCTF2023{ai_is_cool}

<h1> Question 2: Analyse packet2.pcap and find the flag. </h1>

<img width="789" height="340" alt="image" src="https://github.com/user-attachments/assets/e67a06f7-ede4-4ed5-a152-18a7ead9de3d" />

<img width="834" height="404" alt="image" src="https://github.com/user-attachments/assets/3a100137-e05d-483a-9430-50b67d24379a" />
By applying the TCP filter on this line, we can identify the link.

<img width="302" height="99" alt="image" src="https://github.com/user-attachments/assets/8fb26273-3809-42a6-ba4a-97ff67fb7332" />
If we open the link, we can see some weird symbols.

<img width="712" height="73" alt="image" src="https://github.com/user-attachments/assets/8f9ca0f3-2f4b-4fe8-bcd8-54465b6c6e1c" />

<img width="790" height="419" alt="image" src="https://github.com/user-attachments/assets/edeacfdf-75c2-416d-b770-705a3072809e" />

I tried several different methods, but the outputs were different. So, I decided to do it manually, and the flag is EXMACHINAAVA.

<h1> Question 3: Interpret an Nmap Output </h1>

| Port    | State | Service      | Version                                    |
| ------- | ----- | ------------ | ------------------------------------------ |
| 21/tcp  | Open  | FTP          | vsftpd 2.3.4                               |
| 22/tcp  | Open  | SSH          | OpenSSH 5.3p1                              |
| 80/tcp  | Open  | HTTP         | Apache 2.2.8                               |
| 139/tcp | Open  | NetBIOS-SSN  | ddad                                       |
| 445/tcp | Open  | Microsoft-DS | Windows 7 Professional 7601 Service Pack 1 |

What can an attacker do with each port?

FTP

- Attempt anonymous login
- Upload or download files

SSH

- Perform brute-force login attempts
- Use credential stuffing attacks

HTTP

- Launch web-based attacks
- Perform directory enumeration

NetBIOS

- Gather internal network information

SMB

- Perform Remote Code Execution (RCE) attacks

What vulnerabilities are likely present based on the version?

vsftpd 2.3.4

- Known for a backdoor vulnerability (CVE-2011-2523)

OpenSSH 5.3p1

- Outdated version with weak encryption support
- Vulnerable to brute-force attacks

Apache 2.2.8

- Outdated version vulnerable to RCE and XSS attacks

Windows 7 Professional 7601 Service Pack 1

- Vulnerable to EternalBlue (MS17-010)
- Can be exploited using Metasploit

Which one is the highest risk and why?

FTP (vsftpd 2.3.4)

- Contains a built-in backdoor vulnerability
- Does not require brute force or complex exploitation
- Can potentially provide immediate shell access

What attack path can be built from this?

A common attack chain based on similar lab or TryHackMe environments:

- Exploit the vsftpd backdoor through FTP
- Gain initial access to the system
- Enumerate the target system
- Extract data or discover hidden content
- Use discovered credentials to access SSH
- Escalate privileges to gain higher-level access

What should be the remediation?

- Upgrade or remove vsftpd 2.3.4
- Patch and update Windows systems
- Disable unused ports and services
- Update Apache and OpenSSH to secure versions

<h1>Question 4: Identify the OS (OS Fingerprinting) - TTL</h1>
Image 1
<img width="2104" height="747" alt="image" src="https://github.com/user-attachments/assets/d53b7dcc-d656-4f4f-988d-5147fd537377" />
ttl=64
Linux

Image 2
<img width="435" height="297" alt="image" src="https://github.com/user-attachments/assets/31e9a7f5-be04-4d7d-acce-7217b9f874a9" />
Networking equipment

Image 3
<img width="810" height="186" alt="image" src="https://github.com/user-attachments/assets/1fe06d77-ca92-4731-80b3-22e8f91820a7" />
Windows

<h1>Question 5: Analyse the Nessus file</h1>
<img width="1818" height="865" alt="image" src="https://github.com/user-attachments/assets/a28e0f99-df39-4c6e-b5a7-f7535b29f876" />
1. What is the affected Port number
8009
2. What is the affected protocol
TCP AJP Protocol
3.What is the CVSS Score of vulnerability found 9.8

<img width="400" height="364" alt="image" src="https://github.com/user-attachments/assets/8d3e7b55-da71-4cef-9658-52d77f08a65c" />

4. Can you find any exploit related to this vulnerability?
   <img width="396" height="248" alt="image" src="https://github.com/user-attachments/assets/c5c328b2-8f85-45ab-97ea-7e0c43728fc1" />
5. Find CVE for this vulnerability. CVE-2020-1938, CVE-2020-1745
   <img width="351" height="94" alt="image" src="https://github.com/user-attachments/assets/3ea04583-d03e-4f54-90c3-b05cf4e41c93" />

