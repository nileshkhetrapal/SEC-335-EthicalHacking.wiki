# CEWL
CEWL is a custom wordlist generator that crawls websites and creates wordlists based on its findings.

Check out the man page for info on how to use cewl.
-w [filename.txt] will write the output of the cewl crawl into a text file.
--with-numbers will extend the filter range to include numbers as well.
-e includes email addresses found

# rsmagler
Once we get our base word list, we can use rsmanglier to create different letter / number / symbol combos of those words to get some more probable passwords.

Note: rsmanglier gets mad if you feed it more than 5 words

This is the command we ended up using:
sudo rsmangler --file {input file} --output {output file} -x 12 -m 9 -l -s -e -i -p -u -a

In the case of rsmangler all options are on by default these switches turns off the ones we did not need.
The switches mean:
'-x': max length of password
-m: min length of password
-l: lowercase the word
-s: Swap the case of the word
-e: add ed to the end of the word
-i: add ing to end of word
-p: permutate all of the words
-u: uppercase the word
-a: create an acronym based on the words entered.
# Medusa
