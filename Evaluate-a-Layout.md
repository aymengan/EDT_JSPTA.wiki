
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
- Duplicate the number of flexible assembly shops (FAS) layouts and set the seeds for each FAS game object, i.e., the job and machine seed. To reproduce our approach, consider the steps below.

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

### Logging Setup

* Additionally, you should enable **Print Makespan** and **Print Jobs** in order to log the the **makespan values** and the **[Taillard](https://linkinghub.elsevier.com/retrieve/pii/037722179390182M) JSPT instances**.

![Set logging](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20logging.png)

### Inference
* Within each FAS layout, and for each AGV, ensure that you have set the right parameters. For inference, you also have to ensure that you have inserted the corresponding trained policy network, also called brain in unity, into each AGV game object for each FAS game object.

![Set inference](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20inference.png)

### Heuristics (SPT, LPT)

![Set heuristics](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20heuristics.png)

* Click on play within the Unity Editor
* You can observe the five environments in parallel, performing episodes on their respective Taillard JSPTR instance sampled using their unique seeds
* The makespan results of the episodes are printed to the Unity console
* After >11 episodes have been printed, you can again click on play to terminate the evaluation process
* All episode makespan values are now written to the text files
* Under **Assets/Data** text files can be found. If you evaluated on 5 instances you can find 10 text files.
- 5 text files depicting the 5 instances the evaluation was performed on.
- And 5 text files with the makespan values for each individual instance.
* Each text file corresponds to a specific instance, i.e. a specific job and machine seed.
* You should ignore the first makespan value as it is biased due to the overhead in time due to Unity setting up some stuff.
* You can process the Data in any way you see fit. If you want to track your runs in Weights and Biases you can use the script log_metric.py. You have to specify the layout (3x3x2, 6x6x2, …), the method (SPT, LPT, RL), the number of jobs, number of workstations and AGVs manually as well as the path where the text files containing the instance description and the makespan values are.

# NEW

# Introduction

## Overview
A JSPTR configuration is defined by:
- **Number of jobs, workstations, vehicles, and geofences**
- **Placement in the scene**

Each configuration corresponds to a Unity scene file, referred to as a **layout**.

## Configuration Naming Convention
- Denoted as **n x m x k**, where:
  - **n**: Number of jobs
  - **m**: Number of machines
  - **k**: Number of vehicles
- **Training scenes** have a "T" appended (e.g., **6x3x2_T**).
- Variations with identical job counts but different placements are labeled **L1, L2**, etc.

## Flexible Assembly Shops (FAS)
- Duplicate FAS layouts and set seeds for each FAS game object.
- A **job and machine seed pair** is called an **instance**.

### Instances
- **Instance 0 (I.0):** 0 - 50
- **Instance 1 (I.1):** 100 - 150
- **Instance 2 (I.2):** 200 - 250
- **Instance 3 (I.3):** 300 - 350
- **Instance 4 (I.4):** 400 - 450

We evaluated the same JSPT instances used for training. Each instance had a trained policy that was evaluated on the same instance. In the evaluation scenes, five FAS game objects exist, each set to a unique seed pair.

---

# Evaluation

## Preparation
- Follow the [layout preparation process](https://github.com/aymengan/EDT_JSPTA/wiki/Preparing-a-Layout) if using a custom layout.
- Use a **time scale of 1**.
- Disable **training mode** to use **NavMesh** instead of manual position updates.
- Evaluation is supported **only in Unity Editor**.

### Logging Setup
Enable logging for:
- **Makespan values**
- **Taillard JSPT instances**

![Set logging](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20logging.png)

### Parameters
- Set the seed for each FAS game object.
- Insert the trained policy network (**brain**) into each AGV game object.

#### For Inference:
![Set inference](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20inference.png)

#### For Heuristics (SPT and LPT):
![Set heuristics](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20heuristics.png)

## Running Evaluation
1. Click **Play** in the Unity Editor.
2. Observe the 5 parallel environments performing episodes.
3. Makespan results are printed to the Unity console.
4. After **>11 episodes**, click **Play** again to terminate.

### Results
- Results are saved in **Assets/Data**.
- Expect **10 text files** if evaluating 5 instances:
  - **5 files** for instance descriptions.
  - **5 files** for makespan values.

### Data Processing
- Ignore the **first makespan value** (biased due to Unity setup overhead).
- Process data as needed or track runs using **Weights and Biases** with **log_metric.py**.
  - Specify layout, method (SPT, LPT, RL), jobs, workstations, AGVs, and text file paths.