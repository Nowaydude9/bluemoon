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
<img width="471" height="261" alt="image" src="https://github.com/user-attachments/assets/2ac8e4d9-d24a-4888-ab53-d059e50c03e1" />
we have connected into fpt, now we can list files using the ls command
<img width="865" height="145" alt="image" src="https://github.com/user-attachments/assets/531cbc7d-c6d4-466b-8565-0bb8f2fb97a1" />
now download the files using get command
<img width="903" height="224" alt="image" src="https://github.com/user-attachments/assets/6fb58c04-ccdc-4629-a93d-5faee4c8e2c6" />
by using cat command, we can read the content of the files
<img width="916" height="112" alt="image" src="https://github.com/user-attachments/assets/b402fc0d-7240-402b-8345-bceb494ac449" />
from that, we can find username:robin

now run msfconsole
<img width="847" height="123" alt="image" src="https://github.com/user-attachments/assets/3c356858-6c1a-426d-82bf-646531e380e3" />
port 22 is open, so we can use metasploit's SSH login module
<img width="902" height="196" alt="image" src="https://github.com/user-attachments/assets/67d590e2-5183-446a-818c-f38760389b9f" />
<img width="904" height="194" alt="image" src="https://github.com/user-attachments/assets/931d411d-7ab8-4543-a84e-a50585f51676" />
now, configure the options











