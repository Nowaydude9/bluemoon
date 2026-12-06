# bluemoon

firstly, start the machine and check your own ip address on your kali linux
<img width="940" height="514" alt="image" src="https://github.com/user-attachments/assets/b311a147-08de-41eb-91c6-89c3cd7e29f0" />
now we have the attacker ip
now we do the reconnaisance
bash "nmap -sn 192.168.100.0/24"
<img width="798" height="67" alt="image" src="https://github.com/user-attachments/assets/1d4cb7b2-0a72-4435-bbbd-b8f7d97e4134" />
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
<img width="901" height="412" alt="image" src="https://github.com/user-attachments/assets/258d1ca3-1615-4f2e-877f-757636d13705" />
from that action, we have discovered hidden_text
now use the previous url and add hidden_text at the end
<img width="386" height="46" alt="image" src="https://github.com/user-attachments/assets/aeeec987-5267-401b-b556-9f9451f1b938" />
<img width="335" height="116" alt="image" src="https://github.com/user-attachments/assets/9ad76b51-7f6c-47f1-addc-f98ab73fc1db" />
the thank you is clickable
<img width="546" height="447" alt="image" src="https://github.com/user-attachments/assets/e356577f-5706-4523-b189-cea488168966" />
after clicking thank you, it gave us a qr code, now we can try to paste the qr code into a qr decoder
<img width="429" height="143" alt="image" src="https://github.com/user-attachments/assets/694e0afa-60e6-4d57-b45f-ccf3ea51ed02" />
from the qr decoder, we have obtained key information,such as username and password.now we can use that to connect into ftp
<img width="440" height="272" alt="image" src="https://github.com/user-attachments/assets/e9e695da-4992-4f17-9406-78eb4dd692b0" />

we have connected into fpt, now we can list files using the ls command
<img width="865" height="142" alt="image" src="https://github.com/user-attachments/assets/abdd771a-b23d-4520-9874-0d76acb9e8ff" />

now download the files using get command
<img width="884" height="206" alt="image" src="https://github.com/user-attachments/assets/ad75e6c0-6b1e-48cb-a414-6f79d54cc88e" />

by using cat command, we can read the content of the files
<img width="895" height="102" alt="image" src="https://github.com/user-attachments/assets/960128a0-b0b5-4c3f-885e-e73ba0593160" />

from that, we can find username:robin

now run msfconsole
<img width="820" height="104" alt="image" src="https://github.com/user-attachments/assets/0e5d4e5c-2204-4ba5-9cd3-06d16ab96ddf" />

port 22 is open, so we can use metasploit's SSH login module
<img width="892" height="190" alt="image" src="https://github.com/user-attachments/assets/c30976f1-a570-4a42-b53f-9575b01f1cd9" />
now, configure the options
<img width="878" height="235" alt="image" src="https://github.com/user-attachments/assets/91a614d7-54b6-4934-967b-1e379df0e776" />
for the next step, log in as robin with ssh
<img width="868" height="380" alt="image" src="https://github.com/user-attachments/assets/9a253baa-52bb-430a-9459-402410524073" />
check the files available with ls command and open it with cat command
<img width="538" height="170" alt="image" src="https://github.com/user-attachments/assets/aafa3152-7c11-46c4-9e96-3948e1b0184e" />
We have obtained a flag!!!
Now explore the directory to check for more information
<img width="797" height="330" alt="image" src="https://github.com/user-attachments/assets/7b49eca6-7656-4e62-89d7-390b4b3420f2" />
run sudo -l to check the exact commands user is permitted to run with root privileges
<img width="889" height="46" alt="image" src="https://github.com/user-attachments/assets/d9cb87ef-d74f-491f-83e6-a78b8d4db3e4" />
Now run feedback.sh as jerry
<img width="661" height="21" alt="image" src="https://github.com/user-attachments/assets/2cdb7a9b-9185-4378-9e6a-0a81a8280d1a" />
We can get the 2nd flag in jerry's home directory
By horizontal privilege escalation, we can now operate as jerry
<img width="629" height="498" alt="image" src="https://github.com/user-attachments/assets/91910ebb-fce6-4aa9-ab04-fc8f95a2a383" />
id can be used to identify jerry's identity
<img width="772" height="82" alt="image" src="https://github.com/user-attachments/assets/3c42cba0-7e43-4246-bdb6-ba3d542b7f7c" />
Next, exploit the docker access usin command from GTFOBins website that can give us info that allows user to mount the root directory inside a docker container and spawn a root shell
<img width="875" height="109" alt="image" src="https://github.com/user-attachments/assets/ec557786-9024-4cc5-bbb6-09f73826e00e" />
<img width="641" height="74" alt="image" src="https://github.com/user-attachments/assets/5b20b596-6880-41e6-a1c4-7d7f09753e77" />
We have gained root access because we can run docker as root
<img width="890" height="460" alt="image" src="https://github.com/user-attachments/assets/fe56d556-b527-4770-bebd-b793041c3d81" />
In summary, we have use arp scanning to find ip.
scan ports using nmap
brute force directory using gobuster
find directory using qr
use ftp to install files and get robin's credentials
use ssh brute module to login as robin
find feedback.sh and use sudo -l to discover jerry and then apply privilege escalation to switch to jerry
lastly, using Docker misconfig to mount host filesystem, and then to chroot and spawn root shell








