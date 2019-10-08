This solution goes through all the values from 1 to N.
For each integer value, this program computes the number of each letter in the corresponding roman numeral, none of which are actually generated.

This is done by the following process:
1. Create a "total" variable equal to the i value of the for loop.
2. Start considering numeral letters starting at M (1000), decreasing.
3. While the current total is above this numeral, subtract the numeral and add 1 to the corresponding numeral total.
4. Once the total drops below the current numeral, check for:
    - cases CM, XC, and IX (happens when the total is greater/equal to M-C but greater than CM, i.e. 1000-100 <= i < 1000)
    - cases CD, XL, IV (same thing but with the halfway values (5,50,500))
5. Check for the next numeral letter. (GOTO Step 2)