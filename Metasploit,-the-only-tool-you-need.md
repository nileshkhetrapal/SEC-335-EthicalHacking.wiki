## Start Metasploit
![image](https://user-images.githubusercontent.com/71113185/144521238-42ea0ffc-db74-46ae-9446-57243f2c1caa.png) <br/>

`sudo msfconsole`
# Searching for an exploit
![image](https://user-images.githubusercontent.com/71113185/144521542-afc6142c-83d4-4567-ac3f-6254b3374e66.png) <br/>
A quick nmap scan shows that the target is using vsftpd 2.3.4.

![image](https://user-images.githubusercontent.com/71113185/144521721-b8fcac76-b584-4741-87af-cc6f0db5a1a5.png) <br/>
Metasploit search easily shows a vulnerability we can exploit. Lucky for me the version is supported.<br/>

# Arming and configure
`use %path/to/exploit%`<br/>
![image](https://user-images.githubusercontent.com/71113185/144521904-41b80701-8c82-474f-a016-9051b9e68b0c.png)<br/>
This arms msf with the exploit of our choice.<br/>
`show options`<br/>
![image](https://user-images.githubusercontent.com/71113185/144522091-57ad6387-4986-4d88-abb0-63954c3e887e.png)<br/>
This shows all the options we have to configure. This will also indicate whether or not a setting is required.
In this case I will have to set the RHOST.<br/>
![image](https://user-images.githubusercontent.com/71113185/144522324-ea3bdd3e-cc7e-42d7-984b-6721cdf75567.png)<br/>
# Payload
`show payloads`
![image](https://user-images.githubusercontent.com/71113185/144522813-655c4a65-ff8a-4ca5-9353-4e7cf5442d22.png) <br/>
The first command shows the payloads and the second selects it. The exploit will not work without a compatible payload.
# Exploitation
`exploit` <br/>
![image](https://user-images.githubusercontent.com/71113185/144523026-0282bfdc-cf78-4ad6-8c97-c4200d799d9e.png)

# Reflection
Metasploit has a lot of tools to use. It consolidates everything we have learned so far in the course into a practical tool. I feel more powerful knowing that I understand how these vulnerabilities work in detail. 