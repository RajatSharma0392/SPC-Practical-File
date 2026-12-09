Exp 23: Find Duplicates in an Array

For each element arr[i], the first inner loop checks whether the same value appeared earlier. If yes, continue skips it, so each duplicate is reported only once.
The second inner loop counts how many times the value occurs later in the array.
If the count is more than 1, it is printed with its count.
If nothing was printed, the program says no duplicates were found.