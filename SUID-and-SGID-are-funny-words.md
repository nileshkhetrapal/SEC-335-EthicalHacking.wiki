# What does the jargon mean?
Use [this](https://chmod-calculator.com/) and don't cry.

To find files that have the o+w permissions anywhere on the system.

`find / -maxdepth 5 -type f - perm -o+w 2>/dev/null`

where maxdepth and type can be changed.

To find files that have a different permission:

`find / -perm -4000 -print 2>/dev/null`