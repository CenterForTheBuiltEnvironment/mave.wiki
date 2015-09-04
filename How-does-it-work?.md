### Pre-processing
#### Input file
The program reads an input file as described by the [input file format page](https://github.com/CenterForTheBuiltEnvironment/mave/wiki/Input-file-format). At a minimum, this input file contains a list of datetimes with an associated target measured value (typically either energy consumption or power). Most files also contain other information that affect the target data, usually at least the outdoor dry-bulb air temperature. 

#### Input features
Mave pre-processes the input file into a set of input features and target values. By default, mave splits the datetime 'column' into 5 separate input features representing: the minute; hour of day; day of week; month; and whether or not the datetime was on (or near) a holiday. Mave uses the outdoor drybulb air temperature (if present in the file) to generate additional input features that represent the temperature a number of hours immediately prior to the meaurement at that datetime. This helps captures the lag effects caused by thermal mass, such as an unusally warm or cool night, or a pre-cooling strategy. By default, mave generates 2 additional outdoor dry-bulb temperature input features in the last 24 hours - the temperature 8 hours and 16 hours prior to the current datetime. Mave uses other data in the input file as a single input feature. Examples might include 'total building occupancy' or 'units produced'.

Mave stores the input features in a 2 dimensional array named X and the target data in a 1 dimensional array named y.

#### Standardization
Mave standardizes input features and the target data so that each has zero mean and unit variance (mean value is 0 and standard deviation is 1). This is done to ensure that the machine learning algorithms behave optimally. Once a model is fit to the data

Mave stores the standardized input features in a 2 dimensional array named X_s and the standardized target data in a 1 dimensional array named y_s.

#### Splitting the input data
Mave also needs to know which periods define the pre-retrofit period and which define the post-retrofit period. There are a number of different methods to do this that allow for flexibility:

##### Define a 'test_size': 
This is the simplest method to define the post-retrofit data period. The 'test_size' is the fraction of the file that contains the post-retrofit data. e.g. a value of 0.2 means that the first 80% of the file is the pre-retrofit data and the last 20% of the file is post_retrofit data. 

##### Define a changepoint: 
This allows the user to define multiple periods within the same input file. By default, all of the input file is assumed to be pre-retrofit data. Adding a changepoint with a post-retrofit tag will split the input file into pre- and post-retrofit data at that point. For example, this changepoint means that the post-retrofit period begins on January 5th, 2013 at 00:00.

    [(datetime(2013, 1, 5, 0, 0), Preprocessor.POST_DATA_TAG)]

##### Define a changepoint and discarding some data: 
Similarly, the changepoint feature allows you to specify some data to be discarded from both the pre-retrofit and post-retrofit periods. This can be useful if there is a known period when the measured data is not energy consumption data (the target data) is not representative, and wishes to have excluded from the file. Defining it this way allows the historical input features. For example, this list of changepoints means that the energy consumption data after January 4th, 2014 at 00:00 will be ignored up until the post-retrofit period begins on January 5th, 2014 at 00:00. It is important to note that the historical outdoor air temperature data (if present) will still be used, which is the advantage of using the changepoint feature instead of simply deleting those rows from the input file entirely.

    [(datetime(2014, 1, 4, 0, 0), Preprocessor.DISCARD_TAG),
     (datetime(2014, 1, 5, 0, 0), Preprocessor.POST_DATA_TAG)]

##### Define multiple changepoints: 
Lastly, an unlimited number of changepoints can be defined. This is useful where the 'retrofit' under evaluation is a building controls retrofit that can be switched on and off (perhaps multiple times). For example, the following list of changepoints means the model includes the data before January 1st, 2014 at 00:00 in the pre-retrofit data, discards the next day, includes the following week in the post-retrofit data, discards the next day, includes the following week as pre-retrofit data, discards the next day, and includes all the subsequent data as post-retrofit data.

    [(datetime(2014, 1, 1, 0, 0), Preprocessor.DISCARD_TAG),
     (datetime(2014, 1, 2, 0, 0), Preprocessor.POST_DATA_TAG),
     (datetime(2014, 1, 9, 0, 0), Preprocessor.DISCARD_TAG),
     (datetime(2014, 1, 10, 0, 0), Preprocessor.PRE_DATA_TAG),
     (datetime(2014, 1, 17, 0, 0), Preprocessor.DISCARD_TAG),
     (datetime(2014, 1, 18, 0, 0), Preprocessor.POST_DATA_TAG)] 


### Modeling
Depending on the approach taken to M&V
Using the preprocessed input data, mave uses several different methods to build a model. By default mave will train a model using the following modeling methods: Dummy Regressor, Hour Of Week Bin Regressor, K Nearest Neighbors Regressor, Random Forest Regressor, & Extra Trees Regressor.  

#### Parameter selection for each method
Each of these methods has an associated set of configuration parameters. For example, the simple case of the Hour of Week Bin Regressor might predict using either the mean or the median value of each bin. For these simple methods mave explores all possible combinations. However, the more complex methods typically have more parameters and thousands (or millions) of combinations of these parameters. For these complex methods, mave trains a model using a randomly selected sets of parameter values and iterates this process (default search_iterations=20).

#### Model selection
For each method, mave selects the best performing set of parameter values using k-fold cross validation (default k=10), according to the R2 value. Mave then selects an overall best model also based on the highest R2 value, and this is the final model used for prediction. For the majority of datasets we have looked at, typically this is either the Random Forest Regressor or Extra Trees Regressor.

####