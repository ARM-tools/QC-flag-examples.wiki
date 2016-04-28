If you're reading this page you are not happy with just getting the code to work, you want to understand what is going on. There are many different ideas of how to describe what binary bit manipulation means, this is ours. Hope this helps.

Binary is the representation of a number in base-2 (0,1). Typically numbers are represented in base-10 (0,1,2,...,9) and need to be converted from base-10 to base-2 for use with computers. The use of base-2 values with companion quality control fields is to use the nuber as a binary statement of true/false. Therefore, it is best to not think of the number of powers of 2. That will just lead to confusion.

For the purpose of bit-packing quality control tests, each position is a test. As an example the number 37 in decimal is _000100101_ while 35 is _000100011_. Therefore, the number 37 represents tests 1, 3 and 6 tripped, while 35 represents tests 1, 2 and 6 tripped.

The use of binary for storing which tests were tripped has the added benefit of using the standard tools in any language to perform fast and efficient use of the information to filter data. First lets describe how _000100101_ indicates tests 1, 3 and 6.

Binary, by convention, is written from right to left. If no tests are tripped the value would be _000000000_. Each number moving from right to left is a test so _000100101_ has the first, third and sixth bit switched to 1. 

The next benifit of binary is the bit manipulation tools standard to all languages. By useing the _AND_ binary operators we can efficiently compare two bit-packed numbers to see where a test is tripped in both numbers.

Using the two binary numbers we've been talking about we can see where the two numbers share a tripped test. Comparing each position and indicating where both are set to 1 with a 1 and anything else with a 0 we get:

      test = 987 654 321
             -----------
        37 = 000 100 101
                 AND
        35 = 000 100 011
             -----------
    result = 000 100 001

This result indiate that test 1 and 6 are set in both numbers. Test 3 was set in the first number (37) but not in the second (35). This is "AND'ing" the two numbers. So if we are interested in knowing when test 1, 3 or 6 are tripped all we need to do is create a mask number that has test 1,3 and 6 set (37) then AND it with the data. Typically the AND operator will retun 0 if none of the test match otherwise a bit-packed number of all the tests that match. 

For example:

    37  = 000 100 101
             AND
    274 = 100 010 010
          -----------
      0 = 000 000 000

have no tests tripped in common. The returned value is 0.