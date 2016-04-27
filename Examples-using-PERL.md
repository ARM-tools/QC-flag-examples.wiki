To use the tests decide which tests are relevant to the analysis, and are to be used for masking data from the analysis. [For this example](https://github.com/ARM-tools/QC-flag-examples/wiki/direct-normal-broadband), all tests with an assessment of "Bad" are chosen, except for test 4 which is not in use. The bits used are [1, 2, 3, 5]. Bit 6 is described as "Indeterminate" and will not be part of the mask applied to the data.

    # Create an array of tests to use in the mask to exclude values
    @tests = (1,2,3,5); 

    # Create a single integer mask summarizing all the tests of interest from the @tests array.
    $mask = 0;
    foreach $test (@tests){$mask = $mask + (1 << $test-1)} # $mask is equal to 23 for tests 1,2,3,5

    # Search the companion QC field for at least one of the tests to be tripped.
    #  Replace direct normal broadband data values where the companion QC field 
    #  indicated a test was tripped to the IEEE Not A Number value to exclude 
    #  from further analysis.
    for ($ii=0; $ii<=$#direct_normal_broadband; $ii++){
      $direct_normal_broadband[$ii] = "NaN"+1. if (($qc_direct_normal_broadband[$ii] & $mask) != 0); 
    }

To further explain the results, assume the data and companion QC fields are ten element arrays and equal to the values

    @direct_normal_broadband = (10, 9, -1, -0.1, 11, 20, 50, 110, 12200, 134);
    @qc_direct_normal_broadband = (16, 16, 3, 1, 0, 0, 0, 0, 4, 32);

To apply the mask for bits 1, 2, 3 and 5

    @tests = (1,2,3,5); 
    $mask = 0;
    foreach $test (@tests){$mask = $mask + (1 << $test-1)}
    print sprintf ("%b\n",$mask);
      10111
    for ($ii=0; $ii<=$#direct_normal_broadband; $ii++){
      $direct_normal_broadband[$ii] = "NaN"+1. if (($qc_direct_normal_broadband[$ii] & $mask) != 0); 
    } # $ii for loop
    print "@direct_normal_broadband\n";
      nan nan nan nan 11 20 50 110 nan 134

If a different set of tests were desired the only part that needs to change is 'tests', the rest of the code is independent of datastream or analysis.
    