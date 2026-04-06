# Network-Scanning-ARP-Spoofong-Project

## Description 
This project demonstrates how to discover device on local network and perform ARP spoofing to simulate a Man-in-the-middle (MITM) attack in a controlled lab environment

## Environment 
- Kali Linux (Attacker)
- Windows Virtual Machine (Target)
- Virtual Network (Host-Only / Internal Network) 

## Tools Used 
- ifconfig
- netdiscover
- nmap
- arpspoof

## What I Did 
I creeted a virtual lab using kali linux and a windows machine. than, I scanned the network to identify connected devices, selected a target machine, and performed ARP spoofing to intercept traffic between the target and the geteway.

## Steps
1. Check my IP addewss:
   <img width="1920" height="902" alt="Screenshot_2026-04-06_21-16-03" src="https://github.com/user-attachments/assets/a232b834-0eb2-4cc5-8ed5-77f40b358435" />

2. Discover devices on the network
   <img width="1920" height="902" alt="Screenshot_2026-04-06_21-00-52" src="https://github.com/user-attachments/assets/cce4bbf1-0174-4166-87da-88d7e35e02fe" />

3. Scan the target
   <img width="1920" height="902" alt="Screenshot_2026-04-06_21-04-53" src="https://github.com/user-attachments/assets/84312338-2c80-4459-900f-af2fcbdf4442" />

4. ARP Spoofing (Target -> Geteway)
   <img width="1920" height="902" alt="Screenshot_2026-04-06_21-09-22" src="https://github.com/user-attachments/assets/1d5dc7ff-12cd-4d7e-946e-de9bd3d399b0" />

5. ARP Spoofing (Geteway -> Target)
   <img width="1920" height="902" alt="Screenshot_2026-04-06_21-09-52" src="https://github.com/user-attachments/assets/491d6c98-f4a1-45d6-95b2-48e060726dc5" />

