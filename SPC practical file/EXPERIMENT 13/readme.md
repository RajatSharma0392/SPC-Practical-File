Exp 13: Count Digits and Reverse a Number

The loop runs while temp != 0.
digit = temp % 10 takes the last digit.
count++ counts it, and reverse = reverse*10 + digit builds the reversed number.
temp = temp/10 discards the last digit. 12345 gives 5 digits and 54321.