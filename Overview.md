Mave is a tool for automated measurement and verification. 

## Input and preprocessing
### Input file
The program accepts an input file  as described by the [input file format page](https://github.com/CenterForTheBuiltEnvironment/mave/wiki/Input-file-format). At a minimum, this input file contains a list of datetimes with an associated target measured value (typically either energy consumption or power). Most files also contain other information that affect the target data, such as outdoor drybulb air temperature. 

### Input features
Mave reads an input file and pre-processesit into a set of input features and target values.

### Standardization
Mave standardizes input features and the target data so that each has zero mean and unit variance (mean value is 0 and standard deviation is 1). This is done to ensure that the machine learning algorithms behave optimally. Once a model is fit to the data

### Modeling
Using the preprocessed input data, mave builds a number of models that attempt to predict the target value given a set of input features. Each model uses a different method. By default mave will apply the following models: Dummy Regressor, Hour Of Week Bin Regressor, K Nearest Neighbors Regressor, Random Forest Regressor, & the Extra Trees Regressor.

#### Model selection
Mave selects the best model  


###

 