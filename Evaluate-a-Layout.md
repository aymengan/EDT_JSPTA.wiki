# Introduction
* Open a JSPTR configuration of your choice. A JSPTR configuration is determined by the number of jobs, workstations, vehicles, geofences, and their placement in the scene. For each JSPTR configuration, a Unity scene file exists. We will also equivalently call it a layout.
* We typically denote characteristics of a JSPTR configuration in the formation n x m x k, where n denotes the number of jobs, m denotes the number of machines, and k represents the number of vehicles.
* The scenes used for training have a "T" appended. Exemplarily, for the 6x3x2 layout, 6x3x2_T references the scene used for training. However, 6x3x2 references the scene used for evaluation. Abbreviations like L1 or L2 at the end are used to distinguish different placements of the workstations, machines, vehicles, or geofences and are used to distinguish different layouts with the same number of jobs, machines, and workstations.
* Duplicate the number of flexible assembly shops (FAS) layouts and set the seeds for each FAS game object, i.e., the job and machine seed.
* We call a job and machine seed pair an instance.
* To recreate the whole set of experiments performed within the original work, the JSPTA configurations must be recreated. Alternatively, you can just open the scene files we used that are contained in this repository.
* We have evaluated on JSP instances that were created using the following job seed - machine seed pair:

- Instance 0 (I.0): 0 - 50
- Instance 1 (I.1): 100 - 150
- Instance 2 (I.2): 200 - 250
- Instance 3 (I.3): 300 - 350
- Instance 4 (I.4): 400 - 450

* A more detailed view of our experiment setting can be found in the paper. We have decided to train and evaluate on the same JSPT instances. This means, for every instance, a trained policy exists that was then used to evaluate on the same instance. Thus, in the scene files that were used for evaluation, five different FAS game objects exist, where each FAS game object is set to one unique seed pair.


# Evaluation
* Ensure that you have followed the [layout preparation process](https://github.com/aymengan/EDT_JSPTA/wiki/Preparing-a-Layout), especially if you have designed a custom layout
* Typically, you want to evaluate using a time scale of **1**
* When using a time scale of **1**, **NavMesh** can and should be used instead of our manual position updates, performed when **training mode** is enabled. For that reason, ensure that the **training mode** is disabled.
* Currently, evaluating a layout is only supported using the Unity editor
* Set the seed for each FAS game object. Additionally, you should enable **Print Makespan** and **Print Jobs** in order to log the the makespan values and the Taillard JSPT instances.

![Set logging](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20logging.png)

* Within each FAS layout, and for each AGV, ensure that you have set the right parameters. For inference, you also have to ensure that you have inserted the corresponding trained policy network, also called brain in unity, into each AGV game object for each FAS game object.

* For inference:

![Set inference](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20inference.png)

* For heuristics like SPT and LPT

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