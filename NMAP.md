# NMAP

## SUBNET

### Explain the subnet and use the NMAP Command to scan the services for the whole subnet

- **SUBNET**

  - It is a logical **subdivision** of an **IP network**.

  - A subnet or subnetwork is a smaller network within a larger one, each with its **own unique IP address range**. 

  - Subnets make networks more **efficient** by simplifying routes. 

  - Subnetting is typically done for purposes such as **improving network performance**, **security**, and **management**.

  - Subnetting allows administrators to **group devices together** based on their IP addresses.

  - The size of a subnet depends on the connectivity requirements and the network technology employed.

  - For example,

    - Consider the IP address `192.168.1.0` with a subnet mask of `255.255.255.0` (/24). 

    - `192.168.1` ------> Network Portion, 

    - `0` ------> Host Portion.

- **COMMAND** :

  - To Scan the Services : `sudo nmap -A 192.168.130.0/24`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/e9734e39-2726-4cdc-93d5-704d29160bce)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/2e12600a-3780-4627-9117-930221c6efe3)

- Wireshark Capture :

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/f7d746ee-514b-4d60-ad94-8f436d9649cf)



## FIREWALL

###  What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host

- **FIREWALL**

  - A firewall is software or firmware that prevents unauthorized access to a network. 

  - Its purpose is to establish a barrier between your internal network and incoming traffic from external sources in order to block malicious traffic like viruses and hackers. 

  - Firewalls can be implemented as software, hardware, or a combination of both. 

  - They work by examining the packets of network traffic and comparing them against the set of rules or policies defined by the administrator.

- Types of Firewall : 

  - Packet-filtering Firewalls
  - Proxy Firewalls
  - Circuit-level Gateways
  - Application-level Gateways (Proxy Firewalls)
  - Stateful Multi-layer Inspection (SMLI) Firewalls
  - Next-generation Firewalls (NGFW)
  - Threat-focused NGFW
  - Network Address Translation (NAT) Firewalls
  - Cloud Firewalls
  - Unified Threat Management (UTM) Firewalls

- **COMMAND** :

  - Firewall that protects the host : `sudo nmap -sS -p 1-65535 192.168.130.128`

  - For Filtered Packets : `sudo nmap -sS -T4 scanme.nmap.org`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/2da22414-24a4-40b9-b35e-be214cb074dd)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/14690cfa-2548-49b6-a209-aef581a9fca9)

> If ports are reported as **filtered**, it could indicate the presence of a **firewall** blocking access to those ports.

- Wireshark Capture :

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/2554267b-08c3-4cca-a7d8-7ea2e0c66b44)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/636b8b98-08e5-4e4d-bf38-dad6d3675ccd)

> We can observe that the packets being dropped or rejected (TCP **RST** packets)

> It indicates that a firewall is **filtering** or **blocking** certain type of traffic.



## RUNNING DEVICES

### Use the NMAP command to scan a network and determine which devices are running

- **COMMAND** 

  - `sudo nmap -sn <ip>/<CIDR>`

> `-sn` ------> Scanning Devices Connected to the Network

 - `sudo nmap -sn 192.168.130.127/24`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/4453be4e-7631-485f-b5bc-d977e21733d6)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/0e218624-522e-41eb-92b5-772f81028e55)

- Wireshark Capture :

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/4833575e-0d8e-4f09-90c5-5d38ab3973b6) 



## SCANNING

### What are vertical and horizontal scanning

- **Vertical Scanning**

  - It is also known as service scanning
  - Involves scanning a single host for all the open ports and services that are running on it. 
  - This approach allows for a detailed analysis of the individual host, including the versions of services running, operating system, and other relevant information.

- **Horizontal Scanning**
  - It is also known as port scanning
  - Involves scanning multiple hosts for a specific open port or set of ports. 
  - This approach allows for a quick overview of the network or hosts that may have a specific service or vulnerability present.



## SCAN MULTIPLE HOSTS

### Use the NMAP command to scan multiple hosts. [HINT: Add hosts into a file and scan it]

**(a)** Adding Hosts to the File : `/etc/hosts`

> Go to the `/etc` Directory and Modify the `hosts` file.

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/82dc14c6-a9c7-4be9-87a5-e28f6aab7831)

**(b)** Scan

- **COMMAND** :

  - `sudo nmap vnanditha localhost`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/d9c0e009-e971-47c2-8a50-0c878b041924)

- Wireshark Capture :

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/c2d6d74b-b733-4c6f-a082-313a91686001)



## O/P XML FORMAT

### Use NMAP commands to export the output in XML format

- **COMMAND** : 

  - `sudo nmap -sV <ipaddr> -oX filename.xml`

> `-oX` -------> Outputs scan in XML Format

- `sudo nmap -sV 192.168.130.1 -oX vnanditharesult.xml`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/5e7c4769-8222-45b8-b6b2-ec379e16f0fb)

- `cat vnanditharesult.xml`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/bf97a63b-073e-4d7d-a53a-ae8f573eb436)




## OS INFO HOST

### Use the NMAP command to get OS information about a host

- **COMMAND**

   - `sudo nmap -O <target-ip>`

> `-O` ------> To Get OS Information.

- `sudo nmap -sS 10.11.139.75 -O`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/5bf756b6-bcea-423c-bf6d-8b3213549008)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/057b1733-9ec9-422d-9a25-bb9262461c3c)

> `Too many fingerprints match this host to give specific OS details` -----> means the probes are contradictory or too broad. 

> If there are no ports responding to network traffic, **nmap** cannot effectively fingerprint the OS.

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/3c993a24-805f-42ab-9c0b-6179550358c0)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/80780e37-553c-4bf9-ac1f-ebdeb528005b)

- Wireshark Capture : 

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/c629a0ad-ea63-40a6-9e88-381e5592a326)




## PING SWEEPING

### Explain ping sweeping and Perform ping sweeping using Nmap

- **COMMAND**

   - `sudo nmap -sn <network address>/<CIDR>`

> `-sn` -------> Performs ping scan on the target.

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/a3276c9c-fcfd-41b6-9894-caecfe1e4b76)

- Wireshark Capture : 

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/cd727c19-0911-4bb0-a994-c28b244b3c5b)



## WEB APP FIREWALL

### What is a web application firewall? How do you use Nmap to detect a WAF? Perform WAF fingerprint detection using NMAP

**(a)** **WEB APPLICATION FIREWALL**

  - A Web Application Firewall (WAF) is a firewall that monitors, filters and blocks data packets as they travel to and from a website or web application.
  - It is specifically designed to protect web applications from various types of attacks, such as cross-site scripting (XSS), SQL injection, and other vulnerabilities.
  - A WAF can be either network-based, host-based or cloud-based and is often deployed through a reverse proxy and placed in front of one or more websites or applications.

**(b)** NMAP To Detect 

- COMMAND : `sudo nmap --script http-waf-detect <ipaddr> -Pn`

**(c)** Perform WAF Fingerprint Detection

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/02d528b7-bccf-4ce6-9508-1245f31aec6f)




## EXIF 

### What is EXIF data? Try to find EXIF data of images on a website using NMAP NSE

- **EXIF**

  - EXIF ----> **Exchangeable Image File Format**.
  - It is a **metadata** format that is embedded in image files captured by digital cameras and other devices that capture digital images.
  - **Exif** data can also include information about the camera's make, model, the lens used, and the exposure settings, such as shutter speed, aperture, and ISO.

- **COMMAND** : 

  - `sudo nmap --script http-exif-spider -p80,443 192.168.130.1`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/bfcb028f-8028-45bd-8469-0794e09ef8b7)




## SUBDOMAINS

### Use NMAP NSE to find all subdomains of the website

- **COMMAND**

  - `sudo nmap --script dns-brute.nse <webaddress>`

> `dns-brute` ---------> Enumerates subdomains and their corresponding server IP addresses.

- `sudo nmap -p 80 --script dns-brute nmap.org`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/7d4b43ab-497d-4b22-bad7-322276190dea)




## VULNERABILITY SCAN

### Perform a vulnerability scan on the target host using NMAP NSE

- **COMMAND**

   - `sudo nmap -sV --script=vuln <target ip>`

- `sudo nmap -sV --script=vuln 192.168.130.12`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/f13f82eb-4218-41e2-9a94-87fe02ea51f7)

***


























