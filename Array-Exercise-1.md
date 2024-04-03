
# Problem

The company "Water You Waiting For" provides hot water to houses in a village through a series of underground
pipes, each house having its own pipe for hot water. But the pipes corrode over periods of years and need to be
replaced. Since the company wants to save money, it only does checkups of the pipes once a year, always on the
same date (April 1st
). 

Pipes are replaced only during checkups.
But the company wants to save even more money by skipping checkups when they are not necessary. Since the
pipes corrode at a constant speed, it is enough to have 2 measurements of a pipe’s strength and calculate how much
time remains before it needs to be replaced. This needs to be rounded-down to years, since the repair can only
happen during a checkup – so if a pipe is going to break after 2 years and 11 months, the company needs to replace
it after 2 years, because otherwise the pipe will be broken and leak water for 1 month until the 3rd year checkup.
Write a program which, given two arrays of consecutive strength measurements of all the pipes, calculates the years
a pipe has remaining before it needs to be replaced (after the latest checkup).


# Input
The first line of the standard input will contain a single positive integer number N – the number of pipes. The second
line of the standard input will contain an array of N positive integer numbers, separated by single spaces,
representing the measurements of each pipe, made during last year’s checkup – let’s call them measurements1.
The second line of the standard input is analogous to the first, but contains the measurements from this year’s
checkup – let’s call it measurements2.
So, the strength of pipe i last year was measurements1[i] and this year it is measurements2[i].


# Output
A single line, containing integers separated by single spaces, representing the years remaining until the
corresponding pipe described in the input arrays must be replaced (counting from measurements2). If we call this
array results, then pipe i has to be replaced results[i] years after measurements2[i] was measured.
Restrictions
0 < measurements1[i] <= 1000000000; 0 <= measurements2[i] < measurements1[i];
N will be a positive number less than or equal to 500.


# Example I/O
<img width="628" alt="Screenshot 2024-04-03 at 12 40 33 PM" src="https://github.com/varoonsahgal/cplusplus-fundamentals/assets/25653204/8a3e030c-c569-406c-985c-242dc4a3748b">



