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
- Duplicate the number of flexible assembly shops (FAS) layouts and set the seeds for each FAS game object, i.e., the job and machine seed. Don't forget to rebake the mesh as in the last step of the [layout design process](https://github.com/aymengan/EDT_JSPTA/wiki/Design-and-Customization), especially for every duplicated layout.
- If you are using our scenes containing the layout templates (under **Assets/Scenes/Layouts**, you still have to rebake the mesh globally for every FAS game object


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
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Training_Env.PNG"/>
</p>

**For instance 0:**

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/training%20-%20set%20seeds%20-%20instance%200.png"/>
</p>

**For instance 1:**

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/training%20-%20set%20seeds%20-%20instance%201.png"/>
</p>

### Logging Configuration
- During training, log only the generated JSPTR Taillard instances—not the observed makespans.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/set%20logging%20training.png"/>
</p>

### Important Notes
- Ensure no solver options are set.
- Use GPU for training.
- Behavior type should be set to **Default**.
- Vehicle game objects should have no models or brains assigned.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/prepare%20training.png"/>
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
<img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/train%20editor%20start.png"/>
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
<img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/build%20executable.png"/>
</p>

### Running Training
1. Ensure **mlagents-learn** is installed.
2. Execute:
```mlagents-learn "./configuration.yaml" --run-id sample_JSPTA --env="./path_to_executable" --no-graphics --num-envs 4 --time-scale 10```
You can decide by yourself which parameters you want to pass manually and which you want to fix in the configuration file. The file configuration.yaml also contains all training hyperparameters.
3. Reference the compiled binary in the configuration file or as a parameter in the command above.
4. All data is saved in the results subfolder relative to the command execution path.
