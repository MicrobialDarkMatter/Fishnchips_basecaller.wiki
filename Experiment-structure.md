* **experiment_name** is used to create a folder in ./trained_models, such that all experiment files will be saved there in a predetermined way

* ./trained_models/[experiment_name]/assemblies - contains all tested predictions, alignments and consensus seqquence.
> only used when signal_window_stride < signal_window_size
* ./trained_models/[experiment_name]/report - contains evaluation of an experiment (report.json, and all plots) 
* ./trained_models/[experiment_name]/config.json - copy of configuration file used for the experiment
* ./trained_models/[experiment_name]/model.h5 - trained model
* ./trained_models/[experiment_name]/testing.json - results of testing
* ./trained_models/[experiment_name]/training.npy - training results np array 
> where columns are [train loss, train acc, validation loss, time, learning rate ]
 