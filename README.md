# Cyber Security Internship – Task 1 Report:

Task: Scan Local Network for Open Ports  
Tool Used: Nmap 7.95  
Target Network: 192.168.56.1/24

---

# Scan Command Used

nmap -sS 192.168.56.1/24

# Procedure Followed

1. Installed Nmap: from the [official website](https://nmap.org/download.html).  
2. Identified local IP range using:
   - ipconfig (Windows)

3. Performed TCP SYN scan using:

   nmap -sS 192.168.1.0/24