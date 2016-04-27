# Introduction
Embedded quality control fields use bit-packing to store the results from multiple quality control tests into a single companion quality control (QC) field. The extra code required to fully utilize the companion QC fields may seem daunting at first, but is actually quite simple. 

# Understand the tests performed
Each datastream describes the tests performed on the data values in the netCDF header, including the description of the bit number correlating to the test. The first step in using the companion QC field is to choose which tests to use for masking the data. 

For example, the direct normal broadband companion quality control has [six tests performed on the data](https://github.com/ARM-tools/QC-flag-examples/wiki/Examples-using-IDL). qc_direct_normal_broadband fields as they appear in the netCDF header. Each bit is described with a description attribute (i.e. qc_direct_normal_broadband:bit_1_description) describing the test associated with each bit. If a value meets the test criteria, that bit will be set. 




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

To use the tests decide which tests are relevant to the analysis and are to be used for masking data from analysis.

Next choose the example code from the [language you use](https://github.com/ARM-tools/QC-flag-examples/wiki#examples-in-various-languages). 
