# Introduction
Embedded quality control fields use bit-packing to store the results from multiple quality control tests into a single companion quality control (QC) field. The extra code required to fully utilize the companion QC fields may seem daunting at first, but is actually quite simple.

# Understand the tests performed
Each datastream describes the tests performed on the data values in the netCDF header, including the description of the bit number correlating to the test. The first step in using the companion QC field is to choose which tests to use for masking the data. For example, the standard test in ingested instrument files are valid minimum and valid maximum tests.


