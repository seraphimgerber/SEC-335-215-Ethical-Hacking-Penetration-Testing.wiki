## Lab 6.1 - Password Cracking - Linux

We've exhausted our password guessing tricks and now we need to see what we can do to derive passwords from hashes that we have recovered from an exploited system.  There are several tools we can use.  This lab will continue our adventures against bios.shire.local (10.0.5.21).

---

### Part 1 - 

Q: One of the password guessing victims from last week has a bit more privilege on bios.shire.local than the other users. If you've not cracked that user, do so (you may ask a neighbor what wordlist they used). Leverage that account to become root on 10.0.5.21. When you login as a user, it is a good idea to see what groups they are in. Please don't perform any destructive actions on bios or change any passwords.

A: We SSH'd into all 4 accounts that we cracked and used command *id* to see their privileges. Turns out Pippin has more privilege.

<img width="524" height="59" alt="image" src="https://github.com/user-attachments/assets/b5dbfd35-fa2c-4a79-9856-502e921e35cb" />

Q: Dump the last 3 entries in /etc/passwd file to the terminal using tail. As root, dump the last 3 entries in the /etc/shadow file to the terminal using tail.

A: On Pippin's account (peregrin.took), we escalated our privilege using *sudo -i*, then we ran the commands *tail -n 3 /etc/passwd* and *tail -n 3 /etc/shadow* to get the last 3 entries of each directory.
<img width="944" height="138" alt="image" src="https://github.com/user-attachments/assets/674f28a2-f648-4da6-b513-a3d000ecdde6" />


