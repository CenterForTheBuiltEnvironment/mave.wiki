Welcome to the mave wiki!

Mave is a tool for automated measurement and verification. At it's most simple, the aim is to read energy consumption data from before and after a retrofit (pre-retrofit and post-retrofit data) and to predict how much energy the retrofit saved. Mave does this by training a model(s) to the data and using that model to predict energy consumption during a different period. Mave uses three different approaches to do this.

#### Single Model Measurement and Verification
In this case mave trains one model to the pre-retrofit data and uses the model to predict what the energy consumption would have been during the post-retrofit period if no retrofit had occurred. It then compares the prediction to the actual measured post-retrofit data to estimate how much energy the retrofit actually saved during the post-retrofit period.

#### Dual Model Measurement and Verification
In this case mave trains _two_ models: one to the pre-retrofit data and one to the post-retrofit data. Mave uses each model to predict energy consumption over _the entire period_ contained within the input file. It then compares the two predictions to estimate how much energy would have been saved if the retrofit was done at the beginning of the period (a theoretical scenario). 

#### Dual Model Measurement and Verification Normalized to Typical Meteorological Year Data
In this case mave trains two models: one to the pre-retrofit data and one to the post-retrofit data. Mave uses each model to predict energy consumption for a file that contains Typical Meteorological Year Data. It then compares the two predictions to estimate how much energy the retrofit would save in a typical year. This approach only works if the model was trained on datetime and weather input features alone. For example, if 'total' building occupancy' or 'units produced' were an input feature in the input file, this information will not be present in the TMY file, and thus a predication will not be possible. The previous method is more useful in this case.
