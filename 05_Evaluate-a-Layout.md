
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
- Duplicate the number of flexible assembly shops (FAS) layouts and set the seeds for each FAS game object, i.e., the job and machine seed. To reproduce our approach, consider the steps below. Don't forget to rebake the mesh as in the last step of the [layout design process](https://github.com/aymengan/EDT_JSPTA/wiki/Design-and-Customization), especially for every duplicated layout.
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

A more detailed view of our experiment setting can be found in the paper. We have decided to train and evaluate on the same JSPT instances. This means, for each of the 5 instances, a trained policy exists that was then used to evaluate on the same instance. To reproduce our evaluation approach, duplicate to exactly 5 flexible assembly shop (FAS) game objects, i.e. one game object for each evaluation instance. Ensure that each FAS game object is assigned exactly one instance by setting the **job seed** and **machine seed** properties in the FAS game object.

# Evaluation

## Preparation
* Ensure that you have followed the [layout preparation process](https://github.com/aymengan/EDT_JSPTA/wiki/Preparing-a-Layout), especially if you have designed a custom layout
* Typically, you want to evaluate using a time scale of **1**
* When using a time scale of **1**, **NavMesh** can and should be used instead of our manual position updates, performed when **training mode** is enabled. For that reason, ensure that the **training mode** is disabled.
* Currently, evaluating a layout is only supported using the Unity editor
* Set the seed for each FAS game object.

![evaluation - set seeds](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/evaluation%20-%20set%20seeds.png)

### Logging Setup

* Additionally, you should enable **Print Makespan** and **Print Jobs** in order to log the the **makespan values** and the **[Taillard](https://linkinghub.elsevier.com/retrieve/pii/037722179390182M) JSPT instances**.

![Set logging](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/set%20logging.png)

### Inference
* Within each FAS layout, and for each AGV, ensure that you have set the right parameters. For inference, you also have to ensure that you have inserted the corresponding trained policy network, also called brain in unity, into each AGV game object for each FAS game object.

![Set inference](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/set%20inference.png)

If you want to evaluate our trained models, the **results** folder in the root directory of the project contains the complete output after running the training pipeline for each layout. The models have also been copied to **Environment/Assets/Trained** to make them accessible inside Unity. From there, you can drag a model to the **Model** field for every AGV and every FAS game object to evaluate them.

### Heuristics (SPT, LPT)

![Set heuristics](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/set%20heuristics.png)

## Running Evaluation

* Click on **Play** within the Unity Editor
* You can observe the five environments in parallel, performing episodes on their respective Taillard JSPTR instance sampled using their unique seeds
* The makespan results of the episodes are printed to the Unity console
* After **>11 episodes** have been printed, you can again click on **Play** to terminate the evaluation process. In the following picture you can observe the progress for the instances I.0 - I.4. The first value is an index **i**, the value after the **,** indicates the makespan and the suffix indicates the corresponding instance using the **job seed (js)** and **machine seed (ms)**. Examplarily, you can observe in the following picture that the instance with the job seed 300 and machine seed 350 has 107,92 as a makespan for the first episode.
![evaluation - printed makespans](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/evaluation%20-%20printed%20makespans.png)

# Results

* All episode makespan values are now written to text files
* Under **Assets/Data** text files can be found. If you evaluated on 5 instances you can find 10 text files.
  - 5 text files depicting the 5 instances the evaluation was performed on, in the format ```Jobs-{JobSeed}-{MachineSeed}.csv```
  - And 5 text files with the makespan values for each individual instance, in the format ```{Method}-{JobSeed}-{MachineSeed}.csv```, where {Method} is NN if a neural policy is evaluated, or SPT or LPT when a heuristic is evaluated.
* Each text file corresponds to a specific instance, i.e. a specific job and machine seed.

# Data Processing

* You should ignore the **first makespan value** in each text file (biased due to Unity setup overhead).
* You can process the data in any way you see fit.