## Class Activity 10.1 - Linux - Permission Vulnerabilities

---

Q: Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program and execute the program as a normal user.

A: Use command *sudo chown root:root effective_user* to change ownership permissions.

Q: Hit the internet and find a means to search for suid programs across your kali system. Do so as a normal user as this is a privilege escalation technique you might use. Make sure to document this. You will need to deal with permissions errors by piping those to /dev/null. Provide a screenshot showing your command and listing similar to that below. Your own sudo program should be in the list.

A: I used command *find / -type f -perm -u=s 2>/dev/null*. 

Q:  A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.

A: First, I SSH'ed in using *ssh seraphim.gerber@10.0.17.200* and I used my cyber.local credentials. Then, I ran the *find / -type f -perm -u=s 2>/dev/null* command from the last deliverable. I saw /usr/bin/booger, which seems to be the target.
<img width="197" height="63" alt="image" src="https://github.com/user-attachments/assets/32f33498-05c2-4e40-aa02-29eed44d7d23" />


Q: Consider the following screenshot. This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command.

A: I changed the syntax of the previous command to only search the /etc direcrory and only look for the perm type that we added, which resulted in the command *find /etc -type f -perm -o+w 2>/dev/null*.

Q: A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)

A: I SSH'ed back in and ran my previous command, adding a flag to sort for files starting with s, which gave me *find /etc -type f -perm -o+w -name 's*' 2>/dev/null*. I believe the target file is the /usr/share/games/solitaire file.
<img width="254" height="35" alt="image" src="https://github.com/user-attachments/assets/5c1f80d2-6ebe-4f77-be27-61e0a06138ea" />
