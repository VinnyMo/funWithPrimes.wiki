## Untested / Unimplemented Ideas

* Constructing Large Primes<br>
Kind of a bedtime idea. Maybe there's a way to construct a prime number outright. I don't know. Maybe.<br>
* Overflow<br>
Even when the number tested for primality exceeds data type maximum, true/false is still returned. Do some research on overflow to see how this is handled. Maybe there's a trick.<br>
* Big Naturals
* Prime Duos, Prime Quartets, and other non-order-three Prime Series<br>
Do they exist?<br>
Progress: Order 2 Prime Series might have some interesting tid-bits. I made a little progress before my processes wouldn't run anymore on the server. I suspect foul play.<br>
* Modified Sieve of Eratosthenes matrix (Degree of Primality Testing)
* Parallelized Sieve of Eratosthenes - Cyclic distribution of work i.e. with 4 threads core 0 does level 1, core 1 does level 2, core 2 does level 3, core 3 does level 4, core 0 does level 5, etc. Since its rather unpredictable, I think this would be the best way to split up work roughly evenly. Core 0 will still be stuck with the most, maybe do some creative load balancing but that might just be too complicated. They can all modify a huge array of booleans. Shouldn't have any true dependencies.

## Tested / Implemented Ideas

* Large Divisors<br><br>
<u>Description</u><br>
Check primality of large integers starting from n/2 and decrement until you find a divisor.<br><br>
<u>Rational</u><br>
Maybe large numbers tend to have larger divisors than small numbers on average. <br><br>
<u>Test Results</u><br>
Divisors look like they tend to be small numbers, so it didn't do much good to check from n/2 down, things got very much slower.<br><br>
<u>Lessons Learned</u><br>
Still might help a bit if we can continue to check up from 1 with one core and check down from n/2 with another somehow. (Hopefully learn how to in parallel programming) Kind of a divide and conquer method or something.<br><br>

* Useless Maths<br><br> 
<u>Description</u><br>
I want proof that `if(i > (n / 2)) { i = n; break; }` in my brute-force modular primality algorithm actually saves CPU time.<br><br>
<u>Rational</u><br>
Because it should save time, I want proof.<br><br>
<u>Test Results</u><br>
WITHOUT IF (Ran Frequency Test by 1000 to 500000) - 115.540s<br>
WITH IF (Ran Frequency Test by 1000 to 500000) - 63.820s<br><br>
Tests ran on same CPU.<br><br>
<u>Lessons Learned</u><br>
The if statement is obviously beneficial to the algorithm. Told ya so.<br><br>

* Primality Test Parallelization<br><br>
<u>Description</u><br>
I want a hyper-fast primality test. Maybe this can be achieved by splitting up chunks of possible divisors between cores.<br><br>
<u>Rational</u><br>
I could run more tests in less time or test a larger set of numbers.<br><br>
<u>Test Results</u><br>
Nothing really ever helped. In some cases testing certain numbers would be slightly faster.<br><br>
<u>Lessons Learned</u><br>
The only thing a parallelized primality test would help would be the rare cases of somehow "halfway prime" numbers, if you will. For the most composite numbers (most numbers), the smallest divisors will be down around the single digits. It's not until prime or "almost prime" numbers that divisors shoot up into what I would spread out between cores. This actually makes the primality test slower for most of my applications because we're wasting time spreading needless work around.<br><br>

* Fermat's Little Theorem<br><br>
<u>Description</u><br>
I still want a hyper-fast primality test. I had read about Fermat's Little Theorem and someone had said it was much more efficient at testing for primes than my original brute-force method was.<br><br>
<u>Rational</u><br>
I could run more tests in less time or test a larger set of numbers.<br><br>
<u>Test Results</u><br>
I never really completely wrapped my head around the concept behind Fermat's Little Theorem. At least not how it applied to prime numbers. I could see how a^(p-1) was congruent to 1 (mod p), but I didn't really understand why. Come to find out that there are composite numbers that fail this test and appear prime, called Carmichael numbers. This really turned me off to the idea of using Fermat's Little Theorem in my primality testing because I want 100% accuracy.<br><br>
<u>Lessons Learned</u><br>
Sieve of Eratosthenes might be a better method to speed up my primality testing. We'll see.<br><br>

* Sieve Primality Test<br><br>
<u>Description</u><br>
Still lookin' for that hyper-fast primality test. I expanded upon the Sieve of Eratosthenes concept last night and wanted to try it out.<br><br>
<u>Rational</u><br>
Maybe integer addition and array traversal is faster than modular arithmetic.<br><br>
<u>Test Results</u><br>
As for primality testing, it was a bust. Especially with large prime numbers. This makes sense since all I'm doing is modular testing in an even more brute-force way.<br><br>
<u>Lessons Learned</u><br>
Though it's inefficient for testing individual numbers, the Sieve can create enormous lists of primes, prime divisors and the lot in the blink of an eye. So even though it may not be good for testing to see if a number is prime, it's going to be an excellent addition to my repertoire for studying the nature of prime numbers.<br><br>
Also, I've been looking into this idea of sort of a continuous "degree of primality". For example; 2, 4, 6, etc are the "least prime" numbers (I think there might be a "natural" number greater than 8 but less than 9, but I haven't found it yet. It just seems like something is missing when I look at my modified sieve. We'll see.) and 2, 3, 5, 7, etc are the "most prime" numbers. You can find "degrees of primality" by using my modified sieve. To implement this I would have to use a 2D matrix that might suffer time-wise from cache issues, but it's very possible. Quite interesting stuff.<br><br>