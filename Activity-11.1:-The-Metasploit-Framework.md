## Class Activity 11.1 - The Metasploit Framework

Metasploit is a sophisticated tool. It can greatly enhance the efficiency of a pen test. It can also be extended to deal with new exploits as they are discovered. Before launching an exploit, it is advisable to look at the metasploit exploit ruby module description and code. In many cases, they credit the work of someone who took the time to find the exploit by hand.

---

### Revisiting Cupcake

In the following file: Metasploit Framework demonstration-1, there is an illustration of the process of using the Metasploit Framework to achieve a foot hold on cupcake and escalating the privileges to root/Administrator. If you've had experience with Metasploit in the past, feel free to exploit cupcake without use of the documentation. 

1. Ping target to make sure it's up and running

<img width="420" height="148" alt="image" src="https://github.com/user-attachments/assets/1a954d6e-f28a-40b9-b874-d84feefe841e" />

2. Run quick nmap scan to discover open ports

<img width="625" height="331" alt="image" src="https://github.com/user-attachments/assets/28a9fb7e-748b-4d82-ba97-7b6ee34d421a" />

3. Run another nmap scan to discover details on the discovered ports

<img width="613" height="252" alt="image" src="https://github.com/user-attachments/assets/9ecd8514-af41-403d-82f1-d6ebe7f393be" />

4. Investigate port 80

<img width="500" height="158" alt="image" src="https://github.com/user-attachments/assets/f1802a16-7364-43d3-bd56-4883ee1547a0" />

5. Investigate discoveries using Metasploit framework modules

<img width="600" height="70" alt="image" src="https://github.com/user-attachments/assets/0ddf7afa-d836-4151-99b2-00def048bc34" />

6. Start Metasploit and use chosen exploit 

<img width="465" height="89" alt="image" src="https://github.com/user-attachments/assets/aac92b2c-b13c-496e-99dc-7f018c291176" />

<img width="490" height="85" alt="image" src="https://github.com/user-attachments/assets/6e2e77b6-3af7-4a97-8eb8-28440e506d8c" />

7. Configuring the options and running the exploit

<img width="559" height="103" alt="image" src="https://github.com/user-attachments/assets/32e0f1a0-1ddd-4861-bc37-5a8e62471e2e" />

<img width="644" height="76" alt="image" src="https://github.com/user-attachments/assets/e750256a-f413-47a5-befa-1f7a1aa5df1c" />

8. Entering shell and making it more interactive

<img width="357" height="184" alt="image" src="https://github.com/user-attachments/assets/940b1ff3-9777-42ac-b4d5-93c646cf97e3" />

9. Gathering more information

<img width="670" height="86" alt="image" src="https://github.com/user-attachments/assets/5ffb1a21-c4f7-472b-8868-809321bf0f42" />

<img width="576" height="487" alt="image" src="https://github.com/user-attachments/assets/ea163785-16d7-4997-bcd7-bc276a0b469f" />

10. Delivering the files to escalate

<img width="707" height="134" alt="image" src="https://github.com/user-attachments/assets/3de457e3-950b-45f0-ba3d-f53d472b2a5d" />

<img width="244" height="220" alt="image" src="https://github.com/user-attachments/assets/d66bb3d2-f168-4c19-8b42-b056c60b746d" />

11. Execute and run

<img width="285" height="70" alt="image" src="https://github.com/user-attachments/assets/cddad24a-4560-4e2d-8408-a0bfed45422c" />

<img width="213" height="119" alt="image" src="https://github.com/user-attachments/assets/1f65f5d0-88b3-43d2-92b9-17e643094e05" />

---

### Another Target

Gain a foothold on Nancurinir using Metasploit. Provide a series of screenshots that document your interactions with the target via your Metasploit session(s). Alternatively you can use Metasploit on a home target such as metasploitable or hackthebox target for this second target.  

1. Ping target

<img width="382" height="87" alt="image" src="https://github.com/user-attachments/assets/89447d6d-fcd4-4755-838d-1bf9ec8fc434" />

2. Quick nmap scan for open ports

<img width="639" height="305" alt="image" src="https://github.com/user-attachments/assets/990b7fbe-1318-40e6-b9a4-31713325cfc6" />

3. Detailed nmap scan on open port

<img width="618" height="175" alt="image" src="https://github.com/user-attachments/assets/c7918381-94fa-4f6b-8a2e-fad5839df98b" />

4. Investigate open port

<img width="875" height="187" alt="image" src="https://github.com/user-attachments/assets/d465ce9d-e1f4-4f54-ad29-8452f518da97" />

5. Research what we have discovered so far

<img width="554" height="483" alt="image" src="https://github.com/user-attachments/assets/d9e234d7-48ba-4145-8cf7-6520b1beeb30" />

6. Search under Metasploit modules

<img width="623" height="56" alt="image" src="https://github.com/user-attachments/assets/b334603e-0e9a-4188-8058-8c19852e5fef" />

7. Starting metasploit and using chosen exploit

<img width="390" height="66" alt="image" src="https://github.com/user-attachments/assets/ebb70a5d-4d63-408b-bc9e-256abafcdbdc" />

<img width="479" height="52" alt="image" src="https://github.com/user-attachments/assets/1f3be0bc-f344-479f-b76a-9990d9342818" />

8. Selecting options

<img width="923" height="441" alt="image" src="https://github.com/user-attachments/assets/8fb5bd77-dc91-4c07-bc46-8304e0dc5c28" />



---

### Assignment Reflections