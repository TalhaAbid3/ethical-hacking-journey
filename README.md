# Day 1 - Lab Setup | Ethical Hacking Journey

## Setup
- Attacker: Kali Linux - 192.168.56.102
- Victim: Metasploitable 2 - 192.168.56.101
- Network: Internal Network (intnet) in VirtualBox

## What I Fixed
- UEFI boot error fixed by disabling UEFI, using BIOS mode
- No IP issue fixed by setting static IP with ifconfig / ip addr

## Proof
- ping 192.168.56.101 -> 64 bytes replies, 0% loss
- nmap 192.168.56.101 -> Open ports: 21,22,23,25,53,80,111,139,445,3306,5432,5900,8009,8180

## Commands Used
sudo ifconfig eth0 192.168.56.101 netmask 255.255.255.0 up
sudo ip addr add 192.168.56.102/24 dev eth0
ping 192.168.56.101
nmap 192.168.56.101
