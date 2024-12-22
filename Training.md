**TODO: Add setting seed**
# Configuring the Training parameters
* We recommend defining all training and simulation parameters in the file _configuration.yaml_
* For each performed training run, the configuration file is present in the repository under **todo**
* For understanding the meaning behind each parameter, you can consider this [overview](https://unity-technologies.github.io/ml-agents/Training-Configuration-File/)

# Training a Layout using the Unity Editor

* Ensure that you have a Python environment set up where **mlagents-learn** is installed.
* Run, e.g., _mlagents-learn "configuration.yaml" --run-id sample_JSPTA --time-scale 10_. You can decide by yourself which parameters you want to pass manually and which you want to fix in the configuration file. The configuration file _configuration.yaml_ also contains all training hyperparameters
* Click on play within the Unity Editor. You can now observe the training status. The outputted link allows you to track the training progress live using **Tensorboard**
* All data can be found in the results subfolder (out of the folder where **mlagents-learn** was ran

# Training a Layout using the Cluster

* Build a binary of the Unity Scene. We recommend compiling a dedicated server binary
* Ensure that you have a Python environment set up where mlagents-learn is installed.
* Run e.g. mlagents-learn "./configuration.yaml" --run-id sample_JSPTA --time-scale 10. You can decide by yourself which parameters you want to pass manually and which you want fo fix in the configuration file. configuration.yaml contains also all training hyperparameters
* Reference the binary in the configuration file or pass id as an parameter to mlagents-learn
* We recommend using the no-graphics when training on the cluster
* Click on play within the Unity Editor. You can now observe the training status. The outputted link allows you to track the training progress live using Tensorboard
* You have to run **Tensorboard** in the folder where the **Tensorboard** event files are
