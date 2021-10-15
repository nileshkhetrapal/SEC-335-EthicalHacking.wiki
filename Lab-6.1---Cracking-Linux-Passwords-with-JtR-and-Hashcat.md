# Understanding the linux Shadow file:
![image](https://user-images.githubusercontent.com/71113185/137446361-2616cd79-7520-4551-b1a3-7e10c47c2c8e.png)  
hash alogrithms:
`$1$` = MD5
`$2a$` = Blowfish
`$2y$` = Blowfish
`$5$` = SHA-256
`$6$` = SHA-512
# Unshadow
unshadow is a command line tool that formats `/etc/passwd` and `/etc/shadow` into a readable format. This is required for certain password crackers such as John the ripper.  
usage-  
`unshadow {passwd file} {shdow file}`  
# Hashcat
Hashcat is a popular password cracker and designed to break even the most complex passwords representation. To do this, it enables the cracking of a specific password in multiple ways, combined with versatility and speed.  

Password representations are primarily associated with hash keys, such as MD5, SHA, WHIRLPOOL, RipeMD, NTMLv1, NTMLv2 and so on. They are also defined as a one-way function — this is a mathematical operation that is easy to perform, but very difficult to reverse engineer.  

Hashcat turns readable data into a garbled state (this is a random string of fixed-length size). Hashes do not allow someone to decrypt data with a specific key, as standard encryption protocols allow. Hashcat uses precomputed dictionaries, rainbow tables and even brute-force approaches to find an effective and efficient way to crack passwords.   

![image](https://user-images.githubusercontent.com/71113185/137448783-5068b35c-dc3c-4132-abe5-175a605d4d26.png)

`root@kali:~/Desktop# hashcat -m 0 -a 0 -o cracked.txt target_hashes.txt   
/usr/share/wordlists/rockyou.txt`  

`-m 0` designates the type of hash we are cracking (MD5)  
`-a 0` designates a dictionary attack  
`-o cracked.txt` is the output file for the cracked passwords  
`target_hashes.txt`is our input file of hashes  
`/usr/share/wordlists/rockyou.txt` is the absolute path to the wordlist file for this dictionary attack  
