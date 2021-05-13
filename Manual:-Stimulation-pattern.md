# Upload and run stimulation pattern
Stimulation patterns, describing which well should be illuminated at which time point during the experiment, are stored in a pattern file. These files are comma separated value files (.csv), where one row represents an illumination pattern. With the help of the provided template, the patterns can easily be created in any spreadsheet application, like Microsoft Excel or LibreOffice Calc.
Besides storing the stimulation patterns, the pattern file can also contain custom messages which will be shown on LITOS’s screen during the run of the program. 
After an upload on the LITOS configuration webpage, they can be loaded and started with the press of a button. LITOS can save up to 15 different files, so there is no need to always re-upload frequently used patterns. 

## Designing stimulation patterns
The pattern file consists of seven main columns with four helping columns providing the corresponding units. 

1. The **What **column describes which part of the microtiter plate will be illuminated. Different keywords can thereby be used:
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |