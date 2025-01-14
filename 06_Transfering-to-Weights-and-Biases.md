* Open the results folder (inside the directory where mlagents-learn was started)
* Search for the folder where the Tensorboard event files are, in the following called logdir
* Run _wandb sync logdir_
* By default this only converts the training data and corresponding plots to Weights and Biases using the Weights and Biases library
* We also created a Jupyter Notebook (in the utils folder) you can use to simplify the process of transferring your data to Weights and Biases