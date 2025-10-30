## Class Activity 8.1 - Weevely

Webshells like simple-backdoor.php are effective but are not terribly stealthy. Basic IDS/IPS systems will be able to detect "shell-like" behavior by seeing content that looks like commands, prompts and sensitive files like /etc/passwd.

### Weevely Documentation

Weevely is an encrypted webshell designed for post-exploitation on web servers. Unlike traditional webshells that transmit commands in plaintext and are easily detected by IDS/IPS, Weevely encrypts all communication between attacker and target, making it much stealthier. It works in three steps: generate a polymorphic PHP agent with weevely generate <password> <agent.php>, upload that agent to the target's web directory, then connect using weevely http://target-ip/path/agent.php <password>. Each generated agent is unique (polymorphic), so signature-based detection fails. Once connected, you can run standard Linux commands like id, whoami, ls, and cat /etc/passwd just like a normal shell, but the traffic is obfuscated. The key advantage is stealth—network captures won't show readable commands or file contents like they do with simple-backdoor.php, making Weevely significantly harder to detect and analyze.

---

Q: Target pippin with a traditional webshell (one without encryption or obfuscation). Capture a dump of /etc/passwd using Wireshark on your interface. Provide a screenshot that shows the relevant tcp stream similar to the one below.  Create a capture filter on port 80 when you do so.

A: First, I opened Wireshark and started running a capture. Next, I ran *curl http://10.0.5.25/upload/webshellv2.php?cmd=cat?/etc/passwd* to get the contents. I added *tcp.port == 80* at the top to filter and then right-clicked the packet > Follow > TCP Stream for the results.

Q: Investigate weevely (a tool in kali). Create a php agent that is uniquely named, upload the agent to pippin and carry on a session similar to the one shown in the screenshot.  Provide a screenshot of your session.

A: I had to update weevely using the [given source](https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d). I then used *weevely-fixed generate [password] [name].php* to generate an agent then uploaded it to Pippin using the FTP method from the last assignment. Then I ran *weevely-fixed http://10.0.5.25/upload/[name].php [password]. From there, I was connected.

### Assignment Reflections

This assignment was brief and pretty easy. I had to look back at the older lab documentation to remember how to connect to Pippin and upload files. 

## Class Activity 8.2 - Reverse Shells 

A reverse shell occurs when we convince the target to connect to the attacker.  This vastly simplifies command and control because firewall egress rules are nearly always more permissive than ingress rules. Even so, Windows 10 will present us with a problem. In the spirit of living off the land, we will spend some time using target native tools (as opposed to uploading or installing nc on the target) to create a command and control channel between the target and kali.  The "target" is not actually a pen testing target but just a generic Rocky 8.5 Linux server that we can practice on. Some exercises will leverage our previously exploited systems.

---

