# Security Demonstrations

This folder contains cybersecurity demonstrations performed in authorized home-lab and training environments only.

## Exploiting vsftpd 2.3.4 on Metasploitable 2

[Watch the demo video](Demo%20Video.mp4) (under 4 minutes)

1. **Connectivity:** confirmed the target was reachable from Kali Linux with ping
2. **Scanning:** found open ports with Nmap
3. **Enumeration:** ran a service version scan and identified the outdated vsftpd 2.3.4 FTP service
4. **Exploitation:** used the matching Metasploit module to test the known backdoor and obtained a Meterpreter session
5. **Post-exploitation:** carried out basic enumeration of the target

**Fix:** remove or upgrade the affected vsftpd version, disable FTP where it isn't needed, and restrict access to port 21.

## Disclaimer

All demonstrations are conducted only in authorized lab environments. No unauthorized or production systems are tested.
