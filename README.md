# bluemoon

firstly, start the machine and check your own ip address on your kali linux
<img width="940" height="514" alt="image" src="https://github.com/user-attachments/assets/b311a147-08de-41eb-91c6-89c3cd7e29f0" />
now we have the attacker ip
now we do the reconnaisance
bash "nmap -sn 192.168.100.0/24"
<img width="781" height="130" alt="image" src="https://github.com/user-attachments/assets/5a7b99c0-a038-48a2-ae3f-ddd56a67aeba" />
this is for host discovery
now we have the ip address of the target, which is 192.168.100.77
now we can scan the ip address with nmap
<img width="810" height="279" alt="image" src="https://github.com/user-attachments/assets/1b146ead-fa3e-4e23-b1e9-a03c3315ef86" />

For the nex step, open the bluemoon website
<img width="872" height="323" alt="image" src="https://github.com/user-attachments/assets/36e61c03-01fb-4bb9-a0ff-5f8513f2406c" />
now, we can try to scan directories using  gobuster with a few commands
use the command "gobuster dir -u http://192.168.100.77 -w /usr/share/wordlists/dirb/common.txt"
<img width="838" height="520" alt="image" src="https://github.com/user-attachments/assets/58932cb5-ca53-48f7-a41d-47653b1c1ec4" />
"gobuster dir -u htp://192.168.100.77 \ -w /usr/share/wordlists/dirbuster/directory-lists-2.3-medium.txt



