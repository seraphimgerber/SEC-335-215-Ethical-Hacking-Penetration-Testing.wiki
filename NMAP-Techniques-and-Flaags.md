# NMAP Techniques and Flags

## Host Discovery
- `-sn` : Ping scan (no port scan)
- `-Pn` : Skip host discovery, assume host is up

## Port Scanning
- `-p <port>` : Scan specific port (e.g., `-p 3389`)
- `-p <range>` : Scan port range (e.g., `-p 1-6000`)
- `-sS` : TCP SYN scan (default with sudo)
- `-sT` : TCP connect scan (default without sudo)

## Service and Version Detection
- `-sV` : Version detection on open ports
- `-A` : Aggressive scan (OS detection + version detection + script scanning + traceroute)

## Performance and Timing
- `-T4` : Aggressive timing template (faster scans)
- `sudo` : Run with elevated privileges for full functionality

## Output Options
- `-v` : Verbose output
- `-oN <file>` : Save normal output to file

## Example Commands Used
```bash
# Basic host discovery
sudo nmap -sn 10.0.5.21
sudo nmap -sn 10.0.5.2-50

# Single port scan
sudo nmap 10.0.5.31 -p 3389

# Skip host discovery
sudo nmap -Pn 10.0.5.31 -p 3389

# Port range scanning
sudo nmap 10.0.17.131 -p 1-6000

# Version detection
sudo nmap 10.0.17.131 -p 3389 -sV

# Aggressive comprehensive scan
sudo nmap 10.0.17.131 -p 135,139,445,3389 -A

# Default scan (top 1000 ports)
sudo nmap 10.0.5.31