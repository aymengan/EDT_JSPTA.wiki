**TODO: Add setting seed**
Training agents can be easily done using Unity ML-Agents Toolkit. The original configuration file "configuration.yaml" used to train all our agents is included within the repository. To do so follow the next steps:
1. Setup your python environment with a working version of [Unity ML-Agents Toolkit](https://github.com/Unity-Technologies/ml-agents)
2. Open the python command line
3. Run ```mlagents-learn "./configuration.yaml" --run-id sample_JSPTA --time-scale 10```
4. Once ML-agents is ready, click the play button within the environment

We recommend creating an executable and training with no graphics to increase the speed of training and the number of environments that can run in parallel. Within our work we used 4 environments running in parallel with each containing 25 copies of the JSPTA EDT. A sample training environment is shown in the next figure.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/media/Training_Env.PNG"/>
</p>

The resulting training command will look something like this:
```
mlagents-learn "./configuration.yaml" --run-id sample_JSPTA --env="./path_to_executable" --no-graphics --num-envs 4 --time-scale 10
```

To recreate the whole set of experiments performed within the original work, the JSPTA configurations must be recreated. To do so refer to the next section [Design and Customization](#dc) and the Layouts folder of this repository. Additionally, the 5 JSP instances used within the paper were created using the following job seed - machine seed pair:

- Instance 0 (I.0): 0 - 50
- Instance 1 (I.1): 100 - 150
- Instance 2 (I.2): 200 - 250
- Instance 3 (I.3): 300 - 350
- Instance 4 (I.4): 400 - 450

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
