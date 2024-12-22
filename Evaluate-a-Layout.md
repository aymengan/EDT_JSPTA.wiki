* **TODO: Add setting seed**
* Currently, evaluating a layout is only supported using the Unity editor
* Typically, you want to evaluate using a time scale of **1**
* When using a time scale of **1**, **NavMesh** can and should be used instead of our manual position updates, performed when **training mode** is enabled. For that reason, ensure that the **training mode** is disabled.

* Within each FAS layout, and for each AGV, ensure that you have set the right parameters.

* For inference:

![Set inference](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20inference.png)

* For heuristics like SPT and LPT

![Set heuristics](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20heuristics.png)

* If you want to evaluate on 5 different instances, duplicate the **FAS** layout 5 times and for each instance set the corresponding **job seed** and **machine seed** value. Additionally, you should enable **Print Makespan** and **Print Jobs**

![Set logging](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/set%20logging.png)

* Click on play within the Unity Editor
* You can observe the 5 environments in parallel performing episode on their respective instance
* The makespan results of the episodes are printed to the Unity console
* After >11 episodes have been printed you can again click on play to terminate the evaluation process
* All episode makespan values are now written to the text files
* Under **Assets/Data** text files can be found. If you evaluated on 5 instances you can find 10 text files. 5 text files depicting the 5 instances the evaluation was performed on. And 5 text files with the makespan values for each individual instance. Each text file corresponds to a specific instance, i.e. a specific job and machine seed. You should ignore the first makespan value as it is biased due to the overhead in time due to Unity setting up some stuff.
* You can process the Data in any way you see fit. If you want to track your runs in Weights and Biases you can use the script log_metric.py. You have to specify the layout (3x3x2, 6x6x2, …), the method (SPT, LPT, RL), the number of jobs, number of workstations and AGVs manually as well as the path where the text files containing the instance description and the makespan values are.