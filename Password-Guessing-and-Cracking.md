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
medusa -h {Victim IP} -u {user name} -P {Password/passwordlist} -M {Method; http or ssh}
medusa is a network password bruteforcing tool.