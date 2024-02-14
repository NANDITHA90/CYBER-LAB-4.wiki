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

- Command :

  - To Scan the Services : `sudo nmap -A 192.168.130.0/24`

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/e9734e39-2726-4cdc-93d5-704d29160bce)

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/2e12600a-3780-4627-9117-930221c6efe3)

- Wireshark Capture

![image](https://github.com/NANDITHA90/CYBER-LAB-4/assets/85455463/f7d746ee-514b-4d60-ad94-8f436d9649cf)



## FIREWALL

###  What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host














































