## Lab 5.1 - Password Guessing

Last week, during an exploit demonstration, we performed a hydra attack against the samwise account on cupcake.  This week, we will extend this sort of informed guessing attack against another target.  Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.  This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.

---

### Part 1 - NSLookup

Q: Remember, that trick of using a specific DNS server (the one on shire), to lookup a hostname or reverse lookup an IP address? The host we are interested in has the IP of 10.0.5.21. Use nslookup or another comment to determine the actual hostname of the system as provided by DNS.

A: 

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
