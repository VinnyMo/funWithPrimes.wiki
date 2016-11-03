## Primality Test
**Brute-Force Modular Primality Test** on 472,882,027 (a relatively large prime): 3.050s<br>
Naive Sieve of Eratosthenes based Primality Test on 472,882,027: 216.360s<br><br>
NOTE: Trials run on university CPU.

## First Degree Natural Decomposition
Brute-Force Modular Primality Test method to 1,000,000: 182.913s<br>
**Sieve of Eratosthenes method** to 1,000,000: 0.186s<br>

_Extras:_<br>
Sieve of Eratosthenes method to 10,000,000: 2.298s<br>
Sieve of Eratosthenes method to 100,000,000: 29.256s<br><br>
NOTE: Trials run on hyper-threaded 2-core (4 logical cores) i7 processor, not average run-time.

## Prime Frequency
Brute-Force Modular Primality Test method by 1,000 to 1,000,000: 117.113s<br>
Sieve of Eratosthenes method by 1,000 to 1,000,000: 0.137s<br>
**Naive Parallelized Sieve of Eratosthenes method*** by 1,000 to 1,000,000: 0.092s<br> 

_Extras:_<br>
Sieve of Eratosthenes method by 1,000 to 10,000,000: 1.793s<br>
Sieve of Eratosthenes method by 1,000 to 100,000,000: 24.507s<br>
Naive Parallelized Sieve of Eratosthenes method* by 1,000 to 10,000,000: 1.670s<br>
Naive Parallelized Sieve of Eratosthenes method* by 1,000 to 100,000,000: 19.328s<br>
NOTE: Trials run on hyper-threaded 2-core (4 logical cores) i7 processor, not average run-time.<br>

*I say naive because there's some redundant calculations. Since core 0 does multiples of 2, it's a waste of time to have anyone do multiples of 4, or 6, or 8, etc. I mean, I guess I had the same problem with the sequential sieve, but it was okay since I can use that to find "degree of primality" and "natural decomposition". I need to figure out how to optimize somehow.