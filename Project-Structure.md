![](https://user-images.githubusercontent.com/10975610/112839945-0d2a2e00-909f-11eb-9bea-fdd30c89f1c7.png)


## Top level scripts: 
* run_fishnchips.py - train, validate, test a model with console interface
* {train, validate, test}_fishnships.py just runs training, validation and testing separatelly
*  evaluate_experiment.py - create plots, and evaluation report (testing.json has to exist) 

## APIs 
* src/api.py - main application interface (creates new experimen, cleans files, trains, validates, tests) 
* src/data_api.py - handles fetching of data
* src/evaluation_api.py - evaluation of the experiment

## Controllers
* evaluation_controller.py - used to evaluate an experiment. Computes things like mean acc, acc per bacteria, num. of unmatched reads etc.
* file_controller.py - handles all file paths (fixed for each experiment) 
* inference_controller.py - perform inference given a batch and a trained model
* model_controller.py - initialize a model with config
* plotting_controller.py - plot training, validation acc etc. 
* testing_controller.py - test a model 
* training_controller.py - train a model 
* validation_controller.py - validate a model
* ui_controller.py - console interface for run fish

