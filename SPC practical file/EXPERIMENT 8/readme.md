Exp 8: Greatest of Three Numbers and Type Casting

(a) Conditional operator: (a>b) ? ((a>c)?a:c) : ((b>c)?b:c) first compares a and b, then compares the winner with c.
(b) If-else: if a is bigger than both, it is the greatest. Otherwise b is the greatest if it beats c. Otherwise c is the greatest.
(c) Type casting:
a / b with two ints does integer division (7/2 = 3), so the decimal part is lost even though the result is stored in a float.
(float)a / b converts a to float first, giving 3.50.
(int)f drops the decimal part of 5.75.
(int)ch gives the ASCII code of 'A' (65), and (char)66 gives 'B'.
'A' + 3 is ASCII 68, which prints as 'D'.