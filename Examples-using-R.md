    float direct_normal_broadband(time) ;
      direct_normal_broadband:long_name = "Direct Normal Broadband Irradiance broadband scale applied" ;
      direct_normal_broadband:units = "W/m^2" ;
      direct_normal_broadband:valid_min = -0.1.f ;
      direct_normal_broadband:valid_max = 5000.f ;
      direct_normal_broadband:missing_value = -9999.f ;
      direct_normal_broadband:corrections = "broadband scale factor applied" ;
    int qc_direct_normal_broadband(time) ;
      qc_direct_normal_broadband:long_name = "Quality check results on field: Direct Normal Broadband Irradiance broadband scale applied" ;
      qc_direct_normal_broadband:units = "unitless" ;
      qc_direct_normal_broadband:description = "This field contains bit packed values which should be interpreted as listed. No bits set (zero) represents good data." ;
      qc_direct_normal_broadband:bit_1_description = "Data value is negative." ;
      qc_direct_normal_broadband:bit_1_assessment = "Bad" ;
      qc_direct_normal_broadband:bit_2_description = "Value is less than the valid_min." ;
      qc_direct_normal_broadband:bit_2_assessment = "Bad" ;
      qc_direct_normal_broadband:bit_3_description = "Value is greater than the valid_max." ;
      qc_direct_normal_broadband:bit_3_assessment = "Bad" ;
      qc_direct_normal_broadband:bit_4_description = "Not used" ;
      qc_direct_normal_broadband:bit_4_assessment = "Bad" ;
      qc_direct_normal_broadband:bit_4_comment = "Test no longer performed." ;
      qc_direct_normal_broadband:bit_5_description = "solar_zenith_angle > 90" ;
      qc_direct_normal_broadband:bit_5_assessment = "Bad" ;
      qc_direct_normal_broadband:bit_6_description = "solar_zenith_angle > 84" ;
      qc_direct_normal_broadband:bit_6_assessment = "Indeterminate" ;

To use the tests decide which tests are relevant to the analysis and are to be used for masking data from the analysis. For this example, all tests with an assessment of "Bad" are to be chosen, except for test 4 which is not in use. The bits used are [1, 2, 3, 5]. Bit 6 is described as "Indeterminate" and will not be part of the mask applied to the data.

    ; Create a vector of tests to use in the mask to exclude values
    tests = c(1, 2, 3, 5) 

    ; Create a single integer summarizing all the tests of interest from the 'tests' vector.
    ;  For the tests value defined mask is equal to 23.
    mask = sum(bitwShiftL(1, tests-1)) 

    ; Search the companion QC field for at least one of the tests to be tripped.
    ;  The result of the search is an array of indexes where at leat one of the 
    ;  'tests' have been set as true. If none of the tests were tripped a single 
    ;  NULL value is returned.
    index = which(bitwAnd(qc_direct_normal_broadband, mask) != 0)

    ; Replace direct normal broadband data values where the companion QC field 
    ;  indicated a test was tripped to the IEEE Not A Number value to exclude 
    ;  from further analysis. If the index is equal NULL the data array is unchanged.
    direct_normal_broadband[index] = NaN

To further explain the results, assume the data and companion QC fields are ten element vectors and equal to the values

    direct_normal_broadband = c(10, 9, -1, -0.1, 11, 20, 50, 110, 12200, 134)
    qc_direct_normal_broadband = c(16, 16, 3, 1, 0, 0, 0, 0, 4, 32)

To apply the mask for bits 1, 2, 3 and 5

    > tests = c(1, 2, 3, 5)
    > mask = sum(bitwShiftL(1, tests-1))
    > print(intToBits(mask))

Note the integer to bits function returns the binary representation from left to right vs. the standard notation of right to left.

    > [1] 01 01 01 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    > index = which(bitwAnd(qc_direct_normal_broadband, mask) != 0)
    > print(index)
    > [1] 1 2 3 4 9

Apply the mask to the direct normal broadband data vector

    > direct_normal_broadband[index] = NaN
    > print(direct_normal_broadband)
    > [1] NaN NaN NaN NaN  11  20  50 110 NaN 134

If a different set of tests were desired the only part that needs to change is 'tests', the rest of the code is independent of datastream or analysis. This will also work with multi-dimensional data variables.

    

    