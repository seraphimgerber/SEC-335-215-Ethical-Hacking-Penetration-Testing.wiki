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

5. Investigate discoveries using metasploit framework modules

<img width="600" height="70" alt="image" src="https://github.com/user-attachments/assets/0ddf7afa-d836-4151-99b2-00def048bc34" />

6. Start metasploit and use chosen exploit 

<img width="465" height="89" alt="image" src="https://github.com/user-attachments/assets/aac92b2c-b13c-496e-99dc-7f018c291176" />

<img width="490" height="85" alt="image" src="https://github.com/user-attachments/assets/6e2e77b6-3af7-4a97-8eb8-28440e506d8c" />

7. Configuring the options and running the exploit

<img width="559" height="103" alt="image" src="https://github.com/user-attachments/assets/32e0f1a0-1ddd-4861-bc37-5a8e62471e2e" />

<img width="644" height="76" alt="image" src="https://github.com/user-attachments/assets/e750256a-f413-47a5-befa-1f7a1aa5df1c" />


---

### Assignment Reflections