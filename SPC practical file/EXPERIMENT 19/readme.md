Exp 19: Prime Numbers Between Two Limits

isPrime(n) returns 0 for numbers below 2. It checks divisors from 2 while i*i <= n, since checking up to the square root is enough. If any divisor is found it returns 0, otherwise 1.
displayPrimes(low, high) loops through the range and prints each number for which isPrime is true.
main reads the two limits and calls displayPrimes.