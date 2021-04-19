After performing CRC tests using the CRC-13 it was found that CRC basically includes parity checking so adding a seperate parity check was wasteful. CRC checking has now been updated to 14-bit.

The following tests were performed using the new CRC-14 bit implementation with a polynomial of 0x372B, which gives a hamming distance of 6 in a 57-bit range. What this means is that it can detect up to 5 randomly flipped bits a message that is 57 bits long.

Three stress tests have been performed on the 50-bit data with CRC-14. The tests create random data in 7 bytes (the first byte only has the lower 2 bits set) then perform random bit flipping based on three styles.

Bear in mind that the CRC is not in the data and so is not subject to bit flipping.

## Random flipped bits within 14-bit range
Anything over 14 is fairly useless as it will just flip bits back!
```
1 : 0 out of 1000000 false positives, 0.000000%
2 : 0 out of 1000000 false positives, 0.000000%
3 : 0 out of 1000000 false positives, 0.000000%
4 : 0 out of 1000000 false positives, 0.000000%
5 : 0 out of 1000000 false positives, 0.000000%
6 : 0 out of 1000000 false positives, 0.000000%
7 : 0 out of 1000000 false positives, 0.000000%
8 : 0 out of 1000000 false positives, 0.000000%
9 : 0 out of 1000000 false positives, 0.000000%
10 : 0 out of 1000000 false positives, 0.000000%
11 : 0 out of 1000000 false positives, 0.000000%
12 : 0 out of 1000000 false positives, 0.000000%
13 : 0 out of 1000000 false positives, 0.000000%
14 : 0 out of 1000000 false positives, 0.000000%
15 : 0 out of 1000000 false positives, 0.000000%
16 : 0 out of 1000000 false positives, 0.000000%
17 : 0 out of 1000000 false positives, 0.000000%
18 : 0 out of 1000000 false positives, 0.000000%
19 : 0 out of 1000000 false positives, 0.000000%
20 : 0 out of 1000000 false positives, 0.000000%
21 : 0 out of 1000000 false positives, 0.000000%
22 : 0 out of 1000000 false positives, 0.000000%
23 : 0 out of 1000000 false positives, 0.000000%
24 : 0 out of 1000000 false positives, 0.000000%
25 : 0 out of 1000000 false positives, 0.000000%
26 : 0 out of 1000000 false positives, 0.000000%
27 : 0 out of 1000000 false positives, 0.000000%
28 : 0 out of 1000000 false positives, 0.000000%
29 : 0 out of 1000000 false positives, 0.000000%
30 : 0 out of 1000000 false positives, 0.000000%
```
## Flipped bits in a single sequence at random start position
The number 1-30 is the number of consecutive bits that are flipped at a random starting position.
```
1 : 0 out of 1000000 false positives, 0.000000%
2 : 0 out of 1000000 false positives, 0.000000%
3 : 0 out of 1000000 false positives, 0.000000%
4 : 0 out of 1000000 false positives, 0.000000%
5 : 0 out of 1000000 false positives, 0.000000%
6 : 0 out of 1000000 false positives, 0.000000%
7 : 0 out of 1000000 false positives, 0.000000%
8 : 0 out of 1000000 false positives, 0.000000%
9 : 0 out of 1000000 false positives, 0.000000%
10 : 0 out of 1000000 false positives, 0.000000%
11 : 0 out of 1000000 false positives, 0.000000%
12 : 0 out of 1000000 false positives, 0.000000%
13 : 0 out of 1000000 false positives, 0.000000%
14 : 0 out of 1000000 false positives, 0.000000%
15 : 0 out of 1000000 false positives, 0.000000%
16 : 0 out of 1000000 false positives, 0.000000%
17 : 0 out of 1000000 false positives, 0.000000%
18 : 0 out of 1000000 false positives, 0.000000%
19 : 0 out of 1000000 false positives, 0.000000%
20 : 0 out of 1000000 false positives, 0.000000%
21 : 0 out of 1000000 false positives, 0.000000%
22 : 0 out of 1000000 false positives, 0.000000%
23 : 0 out of 1000000 false positives, 0.000000%
24 : 0 out of 1000000 false positives, 0.000000%
25 : 0 out of 1000000 false positives, 0.000000%
26 : 0 out of 1000000 false positives, 0.000000%
27 : 0 out of 1000000 false positives, 0.000000%
28 : 0 out of 1000000 false positives, 0.000000%
29 : 0 out of 1000000 false positives, 0.000000%
30 : 0 out of 1000000 false positives, 0.000000%
```
## Randomly flipped bits
Interestingly this is where the hamming distance shows an any flipped bits less that HD6 are detected.
Also this is where the built-in parity shows up as it detects the odd numbered bit flips.
```
1 : 0 out of 1000000 false positives, 0.000000%
2 : 0 out of 1000000 false positives, 0.000000%
3 : 0 out of 1000000 false positives, 0.000000%
4 : 0 out of 1000000 false positives, 0.000000%
5 : 0 out of 1000000 false positives, 0.000000%
6 : 101 out of 1000000 false positives, 0.010100%
7 : 0 out of 1000000 false positives, 0.000000%
8 : 134 out of 1000000 false positives, 0.013400%
9 : 0 out of 1000000 false positives, 0.000000%
10 : 129 out of 1000000 false positives, 0.012900%
11 : 0 out of 1000000 false positives, 0.000000%
12 : 123 out of 1000000 false positives, 0.012300%
13 : 0 out of 1000000 false positives, 0.000000%
14 : 116 out of 1000000 false positives, 0.011600%
15 : 0 out of 1000000 false positives, 0.000000%
16 : 106 out of 1000000 false positives, 0.010600%
17 : 0 out of 1000000 false positives, 0.000000%
18 : 113 out of 1000000 false positives, 0.011300%
19 : 0 out of 1000000 false positives, 0.000000%
20 : 118 out of 1000000 false positives, 0.011800%
21 : 0 out of 1000000 false positives, 0.000000%
22 : 131 out of 1000000 false positives, 0.013100%
23 : 0 out of 1000000 false positives, 0.000000%
24 : 102 out of 1000000 false positives, 0.010200%
25 : 0 out of 1000000 false positives, 0.000000%
26 : 111 out of 1000000 false positives, 0.011100%
27 : 0 out of 1000000 false positives, 0.000000%
28 : 159 out of 1000000 false positives, 0.015900%
29 : 0 out of 1000000 false positives, 0.000000%
30 : 116 out of 1000000 false positives, 0.011600%
```


