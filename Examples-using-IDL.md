    float direct_normal_broadband(time) ;
      direct_normal_broadband:long_name = "Direct Normal Broadband Irradiance broadband scale applied" ;
      direct_normal_broadband:units = "W/m^2" ;
      direct_normal_broadband:valid_min = 0.f ;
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

To use the tests decide which tests are relevent to the analysis and are to be used for masking data from analysis. For this example all tests with an assessment of "Bad" will be chosen. The bits used are [1, 2, 3, 4, 5]. Bit 6 is described as "Indeterminate" and will not be part of the mask applied to the data.


    tests = [1, 2, 3, 4, 5] ; Array of tests to search for
    mask = TOTAL(ISHFT(1L,tests-1), /PRESERVE_TYPE) ; A single integer representing all the 'tests' of interest
    index = WHERE(qc_direct_normal_broadband AND mask, /NULL) ; Array of indexes where at leat one of the 'tests' have been set as true
    direct_normal_broadband[index] = !Values.F_NAN ; Setting data values where the tests 1, 2, 3, 4, or 5 have been tripped to IEEE Not A Number value to exclude from further analysis