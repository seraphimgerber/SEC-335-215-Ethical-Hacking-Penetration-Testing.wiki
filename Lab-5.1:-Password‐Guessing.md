## Lab 5.1 - Password Guessing

Last week, during an exploit demonstration, we performed a hydra attack against the samwise account on cupcake.  This week, we will extend this sort of informed guessing attack against another target.  Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.  This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.

---

### Part 1 - NSLookup

Q: Remember, that trick of using a specific DNS server (the one on shire), to lookup a hostname or reverse lookup an IP address? The host we are interested in has the IP of 10.0.5.21. Use nslookup or another comment to determine the actual hostname of the system as provided by DNS.

A: We used *nslookup 10.0.5.21 10.0.5.22* to get the hostname from the shire DNS server
<img width="315" height="50" alt="image" src="https://github.com/user-attachments/assets/acab9c4f-067b-40ee-9bc2-f14b75ef1e91" />

---

### Part 2 - Hacking the Shire Staff

_Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization._

_**cewl**_

_The Custom Wordlist Generator(cewl) included in Kali, crawls websites and creates a custom wordlist.  Spend some time reading the man page.  You will need to play with the depth flag to single out a member's biography.  Cewl has some issues and we will work through them as they appear._
_Use cewl to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo and Samwise from http://10.0.5.21/bios. Make sure you crawl the full page as opposed to the shortened version._

_In the interest of time, we will be making a small list.  To do so:_
_* Pay attention to unique/interesting words_
_* Passwords will come from Proper Nouns on the bio pages_
_* Create a separate wordlist for each staff member member_
_* Create a smaller variant of the original where you've trimmed out words that will not likely be a password. (The, and, is, from….)_

If we visit http://10.0.5.21/bios/, we can see there are four subpages we will have to input for results. 

<img width="813" height="465" alt="{B0AFB13F-54C6-4CFC-A20E-780D9421E71C}" src="https://github.com/user-attachments/assets/382f03ca-0808-40f9-a6a2-e6d376a39b4c" />

So, for individual results we can do:

```
cewl -http://10.0.5.21/bios/samwise -w samwise_wordlist.txt
cewl -http://10.0.5.21/bios/frodo -w frodo_wordlist.txt 
cewl -http://10.0.5.21/bios/pippin -w pippin_wordlist.txt 
cewl -http://10.0.5.21/bios/bilbo -w bilbo_wordlist.txt 
```

or to spider all subsites:

```
cewl -d 1 http://10.0.5.21/bios -w bios_wordlist.txt
```

_**Mangling the Wordlist**_

_Making variants of your list of plaintext words is useful.  Cagey users want an easy to remember password but they also want to obfuscate it just a bit to feel secure._

_**rsmangler**_

_rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags._

_Read the man page for rsmangler: Note that switches disable certain "mangles." Select the 4-5 most unique words for each of the target users (so, create 4 lists total). Run rsmangler on each list - in the interest of time._

_* Password sizes will range from 9-12 characters (use min/max)_
_* Ideally, you should have a list under 1,500 entries_
_* The linux "wc" command (aka word count) can show you how many lines are in a file_
_* Record the command you used_

Command used with rsmangler:

```
rsmangler --min 9 --max 12 --file frodo.txt --output frodo_mangled.txt
rsmangler --min 9 --max 12 --file samwise.txt --output samwise_mangled.txt
rsmangler --min 9 --max 12 --file bilbo.txt --output bilbo_mangled.txt
rsmangler --min 9 --max 12 --file pippin.txt --output pippin_mangled.txt
```

---

### Part 3 - Password Guessing

Q: Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. Provide a screenshot of both your command and results.

A: Used command *sudo nmap -sV -p- 10.0.5.21* to get results.

<img width="523" height="177" alt="{51342087-F041-4CFE-92A3-FBF8FA7DC159}" src="https://github.com/user-attachments/assets/cd747742-73a4-4fa6-a5d9-a42988e74277" />

Q: Let's see if we can get a little more information on your website such as hidden directories. Research the dirb command and run it against the webserver. Turn off recursion. Provide a screenshot of anything secret you've found.

A: We used the -r flag to disable recursion and were able to find extra directories.

<img width="294" height="326" alt="{B16CE37D-179C-41C1-BBB2-BFBCD52AED04}" src="https://github.com/user-attachments/assets/5d9336b8-8ded-46d7-9057-3a3c69ce7068" />

Q: The usernames for our http password protected case will be just the first names for our characters. Such as samwise, pippin, bilbo and frodo. Start with one of the group member's output lists from rsmangler to try and guess passwords on the target server. For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. 

A: For this, I got tired of going through individual wordlists, so I combined them through *sort -u bilbo_wordlist.txt frodo_wordlist.txt pippin_wordlist.txt samwise_wordlist.txt > combined_wordlist.txt*. Then I used *grep '^[A-Z]' combined_wordlist.txt > combined_wordlist1.txt* to get rid of words without a capital letter at the start. Then I went in and manually removed ones that aren't names. I tried to mangle this file but it was far too big, and the process would take forever only to be terminated since our boxes have limited space (3GB memory). To get around this, I split the list into 8 parts using *split -l 10 combined_wordlist1.txt part_*. 

I also made a username list to make this easier, one for the http logins and another for the ssh logins. Then, one by one, I mangled all 10 parts and ran them through Hydra using *hydra -L [username_list.txt] -P [mangled_part.txt] 10.0.5.21 http-get /admin*. I had to delete each mangled part afterwards so I could have enough space for the next one. This was really tedious, but I am stubborn and wanted to get all 4 passwords. I probably could've done this better by splitting it manually with the most popular/likely names (like Frodo, Pippin, Samwise, etc.), but I was too lazy and this was easier. And it worked anyway, so.

Q: Brute-forcing web logins can be much faster than some other services. SSH, for example, will often tear-down sessions after 3 failed logins which can slow down password guessing attacks. The target server also has SSH login accounts for the same staff members though their names are formatted first.lastname. (pippin is a nickname (not a first name) and wouldn't be used).

A: See above. We ran our mangled parts through Hydra using *hydra -L [username_list.txt] -P [mangled_part.txt] 10.0.5.21 -t 4 ssh*

---

### Passwords

<details>
  <summary>This contains the cracked passwords. Read at your own risk!</summary>
  
| Username | Password | Service |
|-|-|- |
| bilbo | Rivendell107 | http |
| bilbo.baggins | Frodo2013 | ssh |
| frodo | 1Brandywine | http |
| frodo.baggins | Strider2020 | ssh |
| pippin | adminPippin | http |
| peregrin.took | 28Peregrin | ssh |
| samwise | RosieRosie | http |
| samwise.gamgee | Mallorn79 | ssh | 
  
</details>

