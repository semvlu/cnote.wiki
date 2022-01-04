W1

> 01 Sum, difference, product, quotient, remainder

> 02 Time conversion from sec to hr:min:sec

> 03 Bring in the physical formula

> 04 Estimate fuel cost w/ distance, cost rate (mi/gallon) and price

> 05 Estimate energy needed for a specific mass of water from initial temperature to the final
***

W2

> 01 Currency exchange

> 02 Seperate digits

> 03 Seperate digits

> 04 BMI and its index for human

> 05 Test if a point is on a line or not

> 06 2 circles are overlapped, not overlapped, or one inside another.

> 07 Test if a is b's multiple
***

W3

> 01 Labour wage based on their sales quantity, enter -1 to end (while in != -1)

> 02 Labour wage based on working hours, and can be used for more than once ((while in != 1)

> 03 Enter a number and see if it's a prime number

> 04 Seperate digits

> 05 Test if the numbers of 3 sides can form a triangle

> 06 Seperate digits: Encryption

> 07 Seperate digits: Decryption

> 08 Bring in day of the week formula. Complicated
***

W4

> 01 Print different styles of triangle stars

> 02 Input numbers and print stars

> 03 Total revenue and end: (while in != -1)

> 04 Bring in π formula, precised in series of 10,000, 20,000, till 100,000. Complicated

> 05 Seperate digits

> 06 List all Pythagorean triangle, while c <= 500

> 07 List all prime numbers < 1000

> 08 Find the largest and 2nd largest number from the inputs, using array or function
***

W5

> 01 Find the smallest int n that n^3 > 12,000 

> 02 Factors of an int, separated till prime numbers

> 03 Print pyramid, w/ number sequence

> 04 Summation of a function

> 05 Combinations

> 06 Occurrence of max number

> 07 Twin primes, two int that n, n+2 are both primes

> 08 Palindromic prime
***

W6 All functions

> 01 90° triangle

> 02 Roots of a quadratic equation

> 03 odd or even

> 04 pentagonal numbers

> 05 print an int in its reverse, seperate digits, but w/ a new method:

    int reverse(int n)
    {
        int rev = 0;
        int rem;
    
        while (n != 0)
        {
            rem = n % 10;
            rev = rev * 10 + rem;
            n /= 10;
        }
        return rev;  
    }

> 06 newtons method to find the sqrt. Complicated

> 07 perfect numbers, a num can be summed by its factors including 1, but not the num itself

> 08 Mersenne prime, a num that is a prime and can be expressed in (2^p) - 1 for some int p, reduce prime num time, use: 

    if (sqrt(n) < i)

> 09 emirp, non-palindromic prime num whose reversal is also a prime, use both new method in w6/05 and w5/08 pal(x)
***

W7

> 01 Function, flip coin

> 02 Guess num

> 03 b^e not using pow(b, e)

> 04 Least common multiple

> 05 (a Fibonacci, by for loop    (b Fibonacci, find maximum in %llu

> 06 Gambling

> 07 Hanoi
***

W8

> 01 Combination

> 02 Prime num w/ recursive method

> 03 Education

> 04 Education w/ diff resp

> 05 Education w/ ans accuracy

> 06 Education w/ level selector

> 07 Education w/ +-* selector, choose 4 to be random
***

W9

> 01 A and B, intersection of 2 sets

> 02 Find the row & column w/ most 1s 

> 03 Sort 2D array

> 04 Product of matrices

    #include <string.h>
        int a, d;
        scanf("%d %d", &a, &d);
        int g[a][d];
        memset(g, 0, a * d * sizeof(int) ); // init array w/ var 

> 05 Balls in slots, same method as 04
***

W10

> 01 Roll dice & combinations

> 02 Draw on a 2D array using both matrix & XY coord

> 03 XO game
***

W11

> N/A
***

W12
  
    char *str[4] = {"this", "is", "a", "test"};
    char str[11] = "this is it"; 
    // use scanf or fgets

> 01 Print a string backward, recur

> 02 Palindrome. N/A

> 03 Tokenizing telephone num

> 04 Counting the num of words in a string. N/A

    char a[200];
    fgets(a, sizeof(a), stdin);

> 05 Displaying a sentence with its words reversed

> 06 Alphabetizing a list of strings

> 07 Searching for substrings. N/A

> 08 Random sentences
***

W13

> 01 Factorial. Set var. of string to be appended be:

    char p[300] = "";
    
> 02 Complex num add

> 03 Fraction to its simplest form. Extract more than 1 var inside a string:

    int _1st = strtol(f, &fPtr, 10);
    fPtr = strtok(f, "/");
    fPtr = strtok(NULL, "/");
    int _2nd = strtol(fPtr, &fPtr, 10);
    
> 04 Scientific notation calculation

> 05 Find identical local networks
***

W14

> 01 File merge

> 02 File matching

> 03 File matching w/ multi records

> 04 The tortoise and the hare, print trace of them on the map
***

## # W15
# W15
**kkkk** _mm_ `kkk`
* lll
* fgddfg
1. fdfs
2. fel

> 01 Linked list

> 02 Merge 2 linked lists

> 03 Doubly linked list

> 04 Palindrome

> 05 Stack