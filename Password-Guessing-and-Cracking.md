# Password Guessing and Cracking

A guide with information on password guessing and cracked based on the specifications of Labs 5.1 and 6.1. 

---

# [Lab 5.1: Password‐Guessing](https://github.com/seraphimgerber/SEC-335-215-Ethical-Hacking-Penetration-Testing/wiki/Lab-5.1:-Password%E2%80%90Guessing)

## Q: Notes on using CEWL

A: CEWL (Custom Word List Generator) spiders websites to create custom wordlists based on the site's content. This is useful for targeted password attacks.

**Basic Usage:**

`cewl https://example.com -w wordlist.txt`

**Common Parameters:**
- `-d <depth>` - Spider depth (default 2)
- `-m <length>` - Minimum word length (default 3)
- `-w <file>` - Write output to file
- `--lowercase` - Convert words to lowercase
- `-e` - Include email addresses

**Example:**

`cewl -d 3 -m 6 -w custom_wordlist.txt https://target-company.com`

This command crawls the target company's website to depth 3, extracts words with minimum length 6, and saves them to a wordlist file.

## Q: Notes on using rsmangler with parameters

A: RSMangler takes a wordlist and applies common password mutations (leet speak, years, special characters, etc.) to create more password variations.

**Basic Usage:**

`rsmangler --file input.txt --output mangled.txt`

**Common Parameters:**
- `--file <input>` - Input wordlist
- `--output <output>` - Output file
- `--min <length>` - Minimum word length
- `--max <length>` - Maximum word length
- `--perms` - Generate permutations
- `--pna` - Prepend/append numbers and symbols

**Example Workflow:**

`cewl https://company.com -w base_words.txt`

`rsmangler --file base_words.txt --output mangled_passwords.txt --perms`

First, generate a base wordlist from the target site using CEWL, then mangle it with rsmangler to create variations like "Password123", "P@ssw0rd", etc.

## Q: Notes on medusa, hydra, ncrack - whatever you used

A: These are network authentication brute force tools used for password guessing attacks.

**Hydra:**
Fast network login cracker supporting numerous protocols.

`hydra -l username -P passwords.txt ssh://target-ip`

`hydra -l admin -P wordlist.txt target-ip http-post-form "/login:user=^USER^&pass=^PASS^:incorrect"`

---

# [Lab 6.1: Password Cracking ‐ Linux](https://github.com/seraphimgerber/SEC-335-215-Ethical-Hacking-Penetration-Testing/wiki/Lab-6.1:-Password-Cracking-%E2%80%90-Linux)

## Q: How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash? Some lines don't even have a hash.

A: Password hashes are stored in `/etc/shadow` which requires root/sudo access.

**Extract all shadow file entries:**

`sudo cat /etc/shadow`

**Extract only accounts with actual password hashes:**

`sudo grep -v ':[\*!]:' /etc/shadow`

This filters out lines with `*` or `!` which indicate locked/disabled accounts with no password hash.

**Alternative method to extract only loginable accounts:**

`sudo awk -F: '($2 != "*" && $2 != "!") {print}' /etc/shadow`

This uses awk to parse the shadow file and only print lines where the password field (field 2) is not `*` or `!`, meaning they have an actual hash that can be cracked.

---

## Q: The format of the shadow file, with emphasis on username, algorithm, salt and hash.

A: The `/etc/shadow` file contains one line per user account with colon-separated fields.

**Structure:**
```
username:password:lastchanged:min:max:warn:inactive:expire:reserved
```

**Example:**
```
galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$1bhu1o...tPm10/:19143:0:99999:7:::
```

**Password Field Breakdown:**
```
$algorithm$rounds=N$salt$hash
```

**Components:**
- **username:** `galadriel` - The account username
- **$6$** - Algorithm identifier (SHA-512 in this case)
- **rounds=1000** - Number of hashing iterations
- **poPWvLT/CfA/sxS/** - The salt (random data added to password before hashing)
- **$1bhu1o...** - The actual hash result of (salt + password)

**Other Fields:**
- **19143** - Days since Jan 1, 1970 when password was last changed
- **0** - Minimum days before password can be changed again
- **99999** - Maximum days before password must be changed (essentially never)
- **7** - Warning days before expiration
- Empty fields indicate inactive/expire settings are not configured

The salt ensures that even if two users have the same password, their hashes will be different. The algorithm and rounds determine how the password is hashed.

---

## Q: Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm. Link to that.

A: **Algorithm Reference Table:**

| Shadow Code | Algorithm | Hashcat Mode | JtR Format |
|-------------|-----------|--------------|------------|
| `$1$` | MD5 | 500 | md5crypt |
| `$2a$` or `$2y$` | Blowfish (bcrypt) | 3200 | bcrypt |
| `$5$` | SHA-256 | 7400 | sha256crypt |
| `$6$` | SHA-512 | 1800 | sha512crypt |
| `$y$` | yescrypt | 29600 | - |

**Reference Link:** [Hashcat Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)

This page provides comprehensive information about hash types, their identifiers, and the corresponding hashcat modes needed to crack them. Always verify the algorithm code in your shadow file and use the matching mode number.

---

## Q: The use of unshadow

A: The `unshadow` utility combines `/etc/passwd` and `/etc/shadow` files into a single format that John the Ripper can process.

**Syntax:**

`unshadow passwd_file shadow_file > unshadowed.txt`

**Example:**

`unshadow /etc/passwd /etc/shadow > unshadowed.txt`

**What it does:**
- Merges user account information from `/etc/passwd` with password hashes from `/etc/shadow`
- Creates a combined file where each line contains complete user information including the password hash
- The output format is what JtR expects for cracking

**Why it's needed:**
Linux separates user account data (passwd) from password hashes (shadow) for security. Unshadow reunites them so password cracking tools can process both the username and hash together.

---

## Q: Cracking with john

A: John the Ripper (JtR) is a popular password cracking tool.

**Basic wordlist attack:**

`john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt`

**Specify hash format explicitly:**

`john --format=sha512crypt --wordlist=wordlist.txt unshadowed.txt`

**Show cracked passwords:**

`john --show unshadowed.txt`

**Important Notes:**
- ALWAYS use `--wordlist` parameter to avoid slow incremental mode
- Match the format to your hash type (sha512crypt for $6$, md5crypt for $1$, etc.)
- Rockyou wordlist contains ~14 million common passwords and is highly effective
- If rockyou is compressed (.gz), uncompress it first: `sudo gunzip /usr/share/wordlists/rockyou.txt.gz`

**Performance:**
Wordlist attacks typically complete in minutes to hours depending on wordlist size and hash complexity. Never rely on brute force (incremental mode) as it takes days/years.

---

## Q: Cracking with hashcat

A: Hashcat is generally faster than John the Ripper, especially with GPU acceleration.

**Basic syntax:**

`hashcat -m <mode> -a <attack> -o output.txt hashfile wordlist`

**Example for SHA-512 crypt ($6$):**

`hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt`

**Parameters:**
- `-m 1800` - Hash mode for sha512crypt (matches $6$ in shadow file)
- `-a 0` - Attack mode 0 (straight dictionary/wordlist attack)
- `-o cracked.txt` - Output file for cracked passwords

**View results:**

`cat cracked.txt`

**Common Attack Modes:**
- `-a 0` - Straight (wordlist)
- `-a 1` - Combination attack
- `-a 3` - Brute-force
- `-a 6` - Hybrid wordlist + mask

**Finding the correct hash mode:**

`hashcat -h | grep -i "sha512"`

**Getting help:**

`hashcat -h`

**Advantages:**
- GPU acceleration makes it significantly faster than CPU-only tools
- Better performance on large wordlists
- More attack mode options