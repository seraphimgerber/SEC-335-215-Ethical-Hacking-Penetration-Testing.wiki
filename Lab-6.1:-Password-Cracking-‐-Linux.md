## Lab 6.1 - Password Cracking - Linux

We've exhausted our password guessing tricks and now we need to see what we can do to derive passwords from hashes that we have recovered from an exploited system. There are several tools we can use. This lab will continue our adventures against bios.shire.local (10.0.5.21).

---

Q: One of the password guessing victims from last week has a bit more privilege on bios.shire.local than the other users. If you've not cracked that user, do so (you may ask a neighbor what wordlist they used). Leverage that account to become root on 10.0.5.21. When you login as a user, it is a good idea to see what groups they are in. Please don't perform any destructive actions on bios or change any passwords.

A: We SSH'd into all 4 accounts that we cracked and used command *id* to see their privileges. Turns out Pippin has more privilege.

<img width="524" height="59" alt="image" src="https://github.com/user-attachments/assets/b5dbfd35-fa2c-4a79-9856-502e921e35cb" />

Q: Dump the last 3 entries in /etc/passwd file to the terminal using tail. As root, dump the last 3 entries in the /etc/shadow file to the terminal using tail.

A: On Pippin's account (peregrin.took), we escalated our privilege using *sudo -i*, then we ran the commands *tail -n 3 /etc/passwd* and *tail -n 3 /etc/shadow* to get the last 3 entries of each directory.
<img width="944" height="138" alt="image" src="https://github.com/user-attachments/assets/674f28a2-f648-4da6-b513-a3d000ecdde6" />

Q: Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format. Explain this.

A: The results of shadow show us that it is encrypted with SHA-512, since it starts with $6$. Rounds=1000 also specifies that the hashing algorithm was executed 1000 times.

Q: Copy the two excerpts to a week6 directory on kali and name them etc_passwd.txt and etc_shadow.txt respectively. Examine user Galadriel's shadow entry. What is the salt? What is the hashed salt+password? Provide a screenshot that shows each explicitly labeled. Note, you may see a different format between password hashes. Some explicitly indicate the number of "rounds."

A: We exited the SSH section, switched to our EthHack directory, performed a quick *git pull*, then made a new week6 directory. Then, we used command *sudo scp peregrin.took@10.0.5.21:/etc/passwd ./etc_passwd.txt*.
<img width="494" height="40" alt="image" src="https://github.com/user-attachments/assets/ed8737e2-e9c8-4bac-91a1-ba98c6d4eb0e" />

For the shadow file, we had to SSH back in and scp the file from a privileged user. Then, I *mv*ed the file to my EthHack directory.
<img width="972" height="50" alt="image" src="https://github.com/user-attachments/assets/d034c24d-1a78-4cd7-b523-ab9c0e57e8b1" />

Then, we created an image dissecting each section of the entry for user "galadriel."
<img width="918" height="375" alt="image" src="https://github.com/user-attachments/assets/b17d102b-4b2d-48d2-beb2-0d1c721bec93" />

Q: Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR. Provide a screenshot showing your results. 

A: Since I SSHed the full files, I used the *tail -n 3* command and redirected the results into two new files, password.txt and shadow.txt. Then I used command *unshadow password.txt shadow.txt > unshadowed.txt* to get unshadowed files. 
<img width="977" height="151" alt="image" src="https://github.com/user-attachments/assets/0e96f9f3-5589-4798-9415-7dd311a03f4a" />

Next, I ran the John the Ripper command, *john --format=sha512crypt unshadowed.txt*. I left this running for three days while I procrastinated doing my work and got no results. So next, I tried to run it against the rockyou.txt file using *john --wordlist=rockyou.txt unshadowed.txt*.

<img width="630" height="155" alt="image" src="https://github.com/user-attachments/assets/a1b1f7db-92ce-4896-bb35-dcdec56d1de7" />

Only took an hour, and we have our three passwords. 

Q: Let's see if you can reverse engineer the shadow file using python. The grayed out area has the plaintext password for gandalf. In the clear text part, you can see the rounds and the salt. Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry.

A: Using the given syntax, we were able to fill in galadriel's password, round number, and salt to repeat the original hash we stole.

<img width="936" height="123" alt="image" src="https://github.com/user-attachments/assets/e8275bd3-11fa-47a6-a96b-8c514f108751" />

Q: Hashcat as a tool is arguably better than JtR. Cracked hashes will show up in cracked.txt. The -m indicates the method or algorithm that produced the hash. Run hashcat -h, grepping for 1800 and you will see how that works. You will be using hashcat against other types of credentials in future. Crack at least one of the hashes using hashcat and show the result.

A: Using the command *hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt rockyou.txt* we got the password for the user 'gandalf' in about 20 minutes. 

<img width="846" height="46" alt="image" src="https://github.com/user-attachments/assets/e99214ee-293d-4508-a69a-7e3416371f8d" />

---

### Passwords

<details>
  <summary>This contains the cracked passwords. Read at your own risk!</summary>
  
| Username | Password | Service |
|-|-|- |
| gandalf.grey | gandalfrockyou | ssh |
| galadriel | galadrielarwen111 | ssh |
| boromir | BoRomir2000Z | ssh |
  
</details>
