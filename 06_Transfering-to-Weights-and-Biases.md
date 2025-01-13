* Open the results folder (inside the directory where mlagents-learn was started)
* Search for the folder where the Tensorboard event files are, in the following called logdir
* Run _wandb sync logdir_
* By default this only converts the plots and training data to Weights and Biases
* If you also want to log other data like the hyperparameter setting used for training or the resulting .onnx model you can use the script **tb_to_wandb.py**. You have to specify the run you want to add information to by the run id within the script. The same holds for the data.