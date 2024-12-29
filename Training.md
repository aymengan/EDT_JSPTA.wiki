# Introduction
* Open a JSPTR configuration of your choice. A JSPTR configuration is determined by the number of jobs, workstations, vehicles, geofences, and their placement in the scene. For each JSPTR configuration, a Unity scene file exists. We will also equivalently call it a layout.
* We typically denote characteristics of a JSPTR configuration in the formation n x m x k, where n denotes the number of jobs, m denotes the number of machines, and k represents the number of vehicles.
* The scenes used for training have a "T" appended. Exemplarily, for the 6x3x2 layout, 6x3x2_T references the scene used for training. However, 6x3x2 references the scene used for evaluation. Abbreviations like L1 or L2 at the end are used to distinguish different placements of the workstations, machines, vehicles, or geofences and are used to distinguish different layouts with the same number of jobs, machines, and workstations.
* Ensure that you have followed the [layout preparation process](https://github.com/aymengan/EDT_JSPTA/wiki/Preparing-a-Layout), especially if you have designed a custom layout
* Training agents can be easily done using [Unity ML-Agents Toolkit](https://unity-technologies.github.io/ml-agents/). The original configuration file "configuration.yaml" used to train all our agents is included within the repository for each JSPTR configuration.
* Duplicate the number of flexible assembly shops (FAS) layouts and set the seeds for each FAS game object, i.e., the job and machine seed.
* We call a job and machine seed pair an instance.
* To recreate the whole set of experiments performed within the original work, the JSPTA configurations must be recreated. Alternatively, you can just open the scene files we used that are contained in this repository.
* We have evaluated on JSP instances that were created using the following job seed - machine seed pair:

- Instance 0 (I.0): 0 - 50
- Instance 1 (I.1): 100 - 150
- Instance 2 (I.2): 200 - 250
- Instance 3 (I.3): 300 - 350
- Instance 4 (I.4): 400 - 450

* A more detailed view of our experiment setting can be found in the paper. We have decided to train and evaluate on the same JSPT instances. This means, for every instance, a trained policy exists that was then used to evaluate on the same instance. To increase training speed, we have duplicated to 25 FAS layouts to sample more data in parallel in a shorter time frame. This can be observed in the following picture:

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/media/Training_Env.PNG"/>
</p>

* **Hint:** During training, you typically want to log the generated JSPTR Taillard instances but not the observed makespans. You can configure it in the following way

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20logging%20training.png"/>
</p>

Each of the 25 FAS game objects was set to the same job and machine seed in our experiment setting.

* You should also ensure that no solver options are set, you use the GPU for training, the behaviour type is set to Default. Additonally, you should also ensure that no model, respectively brain, is present in the vehicle game objects. The following picture illustrates that:

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/prepare%20training.png"/>
</p>

# Configuring the Training parameters
* We recommend defining all training and simulation parameters in the file _configuration.yaml_
* For each performed training run, the configuration files are present in the repository
* To understand the meaning behind each parameter, you can consider this [overview](https://unity-technologies.github.io/ml-agents/Training-Configuration-File/)

# Training a Layout using the Unity Editor

* Ensure that you have a Python environment set up where **mlagents-learn** is installed.
* Run, e.g., ```mlagents-learn configuration.yaml" --run-id sample_JSPTA --time-scale 10```. You can decide by yourself which parameters you want to pass manually and which you want to fix in the configuration file. The configuration file _configuration.yaml_ also contains all training hyperparameters.
* The parameters **env_path** and **num_envs** must not be set when training using the Unity editor.
* Click on play within the Unity Editor. You can now observe the training status. The output link lets you track the training progress live using **Tensorboard**.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/train%20editor%20start.png"/>
</p>

* All data can be found in the results subfolder (out of the folder where **mlagents-learn** was ran


# Training a Layout using the Cluster

* The parameters **env_path** and **num_envs** must be set when training using a cluster.
* We recommend to activate the **no graphics** option to increase the speed of training
* In our experiment setting, we set the parameter **num_envs** to 4. This means that four rollout threads are running in parallel. Since each process contains 25 duplicated FAS game objects, we effectively train on 100 shop floors in parallel.
* Build a binary of the Unity Scene for your target system under **File/Build Settings**. We recommend compiling a dedicated server binary. Ensure that only the scene included in the build matches the scene you want to be included and is not listed there from previous builds. You can add the currently opened scene using the **Add Open Scenes** button. The following picture indicates this, where the greenly marked areas indicate the area depicts or influences which scene is included in the build.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/build%20executable.png"/>
</p>

* Ensure that you have a Python environment set up where mlagents-learn is installed.
* Run e.g. ```mlagents-learn "./configuration.yaml" --run-id sample_JSPTA --env="./path_to_executable" --no-graphics --num-envs 4 --time-scale 10```. You can decide by yourself which parameters you want to pass manually and which you want to fix in the configuration file. The file configuration.yaml also contains all training hyperparameters.
* You have to reference the previously built binary either in the configuration file or as a parameter passed to mlagents-learn as indicated above.

# NEW
# Introduction

## Overview
A JSPTR configuration is defined by the number of jobs, workstations, vehicles, geofences, and their placement in the scene. Each JSPTR configuration corresponds to a Unity scene file, also referred to as a **layout**.

### Configuration Naming Convention
- Characteristics of a JSPTR configuration are typically denoted as **n x m x k**, where:
  - **n**: Number of jobs
  - **m**: Number of machines
  - **k**: Number of vehicles

### Scene Variations
- Training scenes have a **"T"** appended to the layout name. For example:
  - **6x3x2_T**: Used for training
  - **6x3x2**: Used for evaluation
- Variants of layouts with the same configuration (e.g., different placements of objects) are distinguished with abbreviations like **L1** or **L2**.

### Preparation Requirements
Ensure that you have followed the [layout preparation process](https://github.com/aymengan/EDT_JSPTA/wiki/Preparing-a-Layout), especially if you have designed a custom layout
* Training agents can be easily done using [Unity ML-Agents Toolkit](https://unity-technologies.github.io/ml-agents/). The original configuration file "configuration.yaml" used to train all our agents is included within the repository for each JSPTR configuration.
- Duplicate the number of flexible assembly shops (FAS) layouts and set the seeds for each FAS game object, i.e., the job and machine seed.

## Instances and Seeds
- When flexible assembly shop (FAS) layouts are duplicated, seeds for jobs and machines are assigned.
- A job and machine seed pair is called an **instance**.
- We have evaluated on JSP instances that were created using the following job seed - machine seed pair:

### Seed Pairs
- **Instance 0 (I.0):** 0 - 50
- **Instance 1 (I.1):** 100 - 150
- **Instance 2 (I.2):** 200 - 250
- **Instance 3 (I.3):** 300 - 350
- **Instance 4 (I.4):** 400 - 450

A more detailed view of our experiment setting can be found in the paper. We have decided to train and evaluate on the same JSPT instances. This means, for each of the 5 instances, a trained policy exists that was then used to evaluate on the same instance. To increase training speed, we have duplicated 25 FAS layouts, all over the same instance, to sample more data in parallel in a shorter time frame. This can be observed in the following picture:

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/media/Training_Env.PNG"/>
</p>

### Logging Configuration
- During training, log only the generated JSPTR Taillard instances—not the observed makespans.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20logging%20training.png"/>
</p>

### Important Notes
- Ensure no solver options are set.
- Use GPU for training.
- Behavior type should be set to **Default**.
- Vehicle game objects should have no models or brains assigned.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/prepare%20training.png"/>
</p>

# Configuring Training Parameters

### Configuration File
- Define training and simulation parameters in **configuration.yaml**.
- Repository includes configuration files for each training run.
- Refer to this [overview](https://unity-technologies.github.io/ml-agents/Training-Configuration-File/) for parameter explanations.

# Training a Layout Using the Unity Editor

### Setup
1. Ensure **mlagents-learn** is installed in your Python environment.
2. Run the command:
```mlagents-learn configuration.yaml --run-id sample_JSPTA --time-scale 10```
Adjust parameters as needed in the command or alternatively in the configuration file.
3. Leave **env_path** and **num_envs** unset for Unity Editor training.
4. Click **Play** in the Unity Editor. The output link lets you track the training progress live using **Tensorboard**.

<p align="center">
<img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/train%20editor%20start.png"/>
</p>

- All data is saved in the **results** subfolder relative to the command execution path.

# Training a Layout Using a Cluster

### Setup for Cluster Training
1. Set **env_path** and **num_envs** parameters.
2. Enable **no graphics** for faster training.
3. If you want to reproduce our approach, set **num_envs** to 4 for parallel rollout threads (effectively training on 100 shop floors simultaneously with 25 FAS game objects each).

### Building a Binary
- Under **File/Build Settings**, compile a dedicated server binary.
- Include only the required scene in the build by adding it via **Add Open Scenes**.
- Ensure that no other Scenes from previous builds are present there. The following picture indicates this, where the greenly marked areas indicate the area depicts or influences which scene is included in the build.

<p align="center">
<img src="https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/build%20executable.png"/>
</p>

### Running Training
1. Ensure **mlagents-learn** is installed.
2. Execute:
```mlagents-learn "./configuration.yaml" --run-id sample_JSPTA --env="./path_to_executable" --no-graphics --num-envs 4 --time-scale 10```
You can decide by yourself which parameters you want to pass manually and which you want to fix in the configuration file. The file configuration.yaml also contains all training hyperparameters.
3. Reference the compiled binary in the configuration file or as a parameter in the command above.