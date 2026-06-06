Key Idea

For every number:

remainder = number % k

If two numbers have remainders:

r and k-r

their sum is divisible by k.

Therefore, for each pair of remainders (r, k-r):

We can only choose numbers from one group.
Choose the group with the larger count.
Special Cases
Remainder 0
Only one element can be included.
When k is even
Remainder k/2 can contribute at most one element.
Example

Input

4 3
1 7 2 4

Remainders:

1 % 3 = 1
7 % 3 = 1
2 % 3 = 2
4 % 3 = 1

Counts:

Remainder 0 -> 0
Remainder 1 -> 3
Remainder 2 -> 1

Choose the larger group between remainders 1 and 2:

max(3,1) = 3

Output

3
Time Complexity
O(n + k)
Space Complexity
O(k)
