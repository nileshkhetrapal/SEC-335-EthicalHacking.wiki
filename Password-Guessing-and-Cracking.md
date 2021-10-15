# CEWL
CEWL is a custom wordlist generator that crawls websites and creates wordlists based on its findings.

Check out the man page for info on how to use cewl.  
-w [filename.txt] will output .txt.  
--with-numbers will extend the filter range to include numbers as well.  
-e includes email addresses found  

# rsmagler
Rsmangler is a tool used to create a larger wordlist from a smaller wordlist.  

Only input less than 5 words at a time.

This is the command:  
`sudo rsmangler --file {input file} --output {output file} -x {int} -m {int} -l -s -e -i -p -u -a  `

In the case of rsmangler all options are on by default these switches turns off the ones we did not need.  
The switches mean:  
`-x`: max length of password  
`-m`: min length of password  
`-l`: lowercase the word  
`-s`: Swap the case of the word  
`-e`: add ed to the end of the word  
`-i`: add ing to end of word  
`-p`: permutate all of the words  
`-u`: uppercase the word  
`-a`: create an acronym based on the words entered.  
# Medusa

`medusa -h {Victim IP} -u {user name} -P {Password/passwordlist} -M {Method; http or ssh}`

medusa is a network password bruteforcing tool.

Medusa is a modular, speedy, and parallel, login brute-forcer. It is a very powerful and lightweight tool. Medusa tool is used to brute-force credentials in as many protocols as possible which eventually lead to remote code execution. It currently has over 21 modules, some of which are:  PcAnywhere, POP3, CVS, FTP, HTTP, IMAP,  SMB, SMTP (VRFY), SNMP, SSHv2, MS-SQL, MySQL, NCP (NetWare), PostgreSQL, rexec, rlogin, rsh, Telnet, SVN, VNC, VmAuthd and a generic wrapper module.  

`medusa` – to execute the medusa tool  
`-h` – is used to specify the Target Host or IP address  
`-u` – It means username to test  
`-P` – we can use -p to test a single password or -P to use a text file containing a lot of Passwords for Brute Force Attack  
`-M` – It means the name of the module to execute, I am using ssh here.  
`-n` – It means the port number  