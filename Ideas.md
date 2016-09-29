## Untested / Unimplemented Ideas

* Big Naturals
* Prime Duos, Prime Quartets, and other non-order-three Prime Series<br>
Do they exist?<br>
Progress: Order 2 Prime Series might have some interesting tid-bits. I made a little progress before my processes wouldn't run anymore on the server. I suspect foul play.<br>
* Primality Test Parallelization<br>
Progress: Serial for 472882027 - 2.870s, Parallel w/ 2 threads - 1.490s, Parallel w/ 3 threads - 3.030s,Parallel w/ 4 threads - 4.780s

## Tested / Implemented Ideas

* Large Divisors<br><br>
<u>Description</u><br>
Check primality of large integers starting from n/2 and decrement until you find a divisor.<br><br>
<u>Rational</u><br>
Maybe large numbers tend to have larger divisors than small numbers on average. <br><br>
<u>Test Results</u><br>
Divisors look like they tend to be small numbers, so it didn't do much good to check from n/2 down, things got very much slower.<br><br>
<u>Lessons learned</u><br>
Still might help a bit if we can continue to check up from 1 with one core and check down from n/2 with another somehow. (Hopefully learn how to in parallel programming) Kind of a divide and conquer method or something.<br><br>

* Useless Maths<br><br> 
<u>Description</u><br>
I want proof that `if(i > (n / 2)) { i = n; break; }` actually saves CPU time.<br><br>
<u>Rational</u><br>
Because it should save time, I want proof.<br><br>
<u>Test Results</u><br>
WITHOUT IF (Ran Frequency Test by 1000 to 500000) - 115.540s<br>
WITH IF (Ran Frequency Test by 1000 to 500000) - 63.820s<br><br>
Tests ran on same CPU.<br><br>
<u>Lessons learned</u><br>
The if statement is obviously beneficial to the algorithm. Told ya so.