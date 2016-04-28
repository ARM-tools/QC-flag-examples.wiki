For the purpose of bit-packing quality control tests, each position is a test. As an example, the number 23 in binary is _00010111_ while 35 is _000100011_. Therefore, the number 23 represents tests 1, 2, 3 and 5 tripped, while 35 represents tests 1, 2 and 6 tripped.

The use of binary for storing which tests were tripped has the added benefit of using the standard tools in any language to perform fast and efficient use of the information to filter data.

Binary, by convention, is written from right to left. If no tests are tripped the value would be _000000000_. Each number moving from right to left is a test so _000100011_ has the first, second and sixth bit switched to 1. 

The next benefit of binary is the bit manipulation tools standard to all languages. By using the _AND_ binary operators we can efficiently compare two bit-packed numbers to see where a test is tripped in both numbers.

Using the two binary numbers we've been talking about we can see where the two numbers share a tripped test. Comparing each position and indicating where both are set to 1 with a 1 and anything else with a 0 we get:

      test = 987 654 321
             -----------
        23 = 000 010 111
                 AND
        35 = 000 100 011
             -----------
    result = 000 000 011

This result indicate that test 1 and 2 are set in both numbers. Test 3 and 5 were set in the first number (23) but not in the second (35). This is "AND'ing" the two numbers. So if we are interested in knowing when test 1, 2, 3 or 5 are tripped all we need to do is create a mask number that has test 1, 2, 3 and 5 set (23) then AND it with the data. Typically the AND operator will return 0 if none of the test match otherwise a bit-packed number of all the tests that match. 

For example:

    23  = 000 010 111
             AND
    264 = 100 001 000
          -----------
      0 = 000 000 000

have no tests tripped in common. The returned value is 0.

Once again we can use vector processing to perform most of the work for us with a single line of code. By AND'ng our single _mask_ value with the vector of our companion QC field will indicate if any of the tests have been tripped. A value of 0 indicates none of the tests were tripped while a value other than zero indicates which tests were tripped in common. The code examples take advantage of the native method for using vector processing to search for where the comparison is not 0 and then setting the corresponding data value to NaN.