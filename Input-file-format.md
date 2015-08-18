There are example input files in the data subfolder that comes as part of the mave installation. The formatting requirements are described below in detail:

###Metadata section
Up to the first 100 lines of the file can be used to describe the input file. If 'country' is entered, and the value below it matches '**us**', then mave will also include standard federal holidays in the United States as an available input feature to the model.

###Column name requirements for the data section:
The first column must be named: '**timeLOCAL**'. As that implies, this column should contain the local datetime at which the other data was measured. This is also sometimes called a timestamp. The standard format that mave uses is "%m/%d/%y %H:%M". Input data using that format will be processed slightly faster than other formats, however as long as the format is consistent and logical, it will still be read successfully. 
The column containing the target data (e.g. energy consumption data) must be named: '**wbelectricitykWh**'.
To use outside air temperature data from a previous time period as an input feature for a model (where applicable), the column containing weather data must be named: '**dboatF**'. We recommend using this feature if you have outside air temperature data as it can capture the effects of precooling, the impact of a warmer or a cooler night on otherwise identical data later in the day, etc.
Any other columns of data must be named (but it can be any arbitrarily selected name) or that data will be ignored and not used as an input feature

###Opening an example csv file in a text editors will show something like this:

    buildingID,zip,country,floorarea.SF,buildingtype.STR
    cbe_08,94720,us,238270,education-college_university
    some other information
    even more information
    etc. (up to 100 lines)
    
    time.LOCAL,wbelectricity.kWh,dboat.F,
    1/29/2012 12:45,107,59.381,
    1/29/2012 13:00,106,60.15,
    1/29/2012 13:15,107,60.759,
    1/29/2012 13:30,113,60.469,
    1/29/2012 13:45,109,60.525,
......