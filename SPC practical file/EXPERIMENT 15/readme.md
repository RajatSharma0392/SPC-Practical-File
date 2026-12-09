Exp 15: Switch Case Programs

(a) Vowel or consonant:
Reads one character.
The ten vowel cases (lower and upper case) share one printf because cases without break fall through to the next.
Anything else goes to default and prints Consonant. The program assumes the input is an alphabet.
(b) Positive, negative or zero:
switch(num > 0) switches on a true/false result, where 1 means positive.
If it is 0, an inner switch(num < 0) decides: 1 means Negative, 0 means Zero.