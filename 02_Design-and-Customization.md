There are many predefined layouts available under **Assets/Scenes**, however, if you want to create your own layout, you can follow the following steps:

* Open the **Sample JSPTA** scene under **Assets/Scenes**
* Delete all child game objects of **FAS** (marked in blue on the left side):

![Delete Children](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/delete%20children.png)

* Prefabs can be found under **Assets/Prefabs**
* Insert a new **Shop Floor** as a child game object of **FAS** and resize it to the desired dimensions in the following way:

![Insert shop floor](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Insert%20shop%20floor.gif)


* The resizing of the dimensions of a game object can be performed in the following way:

![Resize shop floor](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/resize%20shop%20floor.gif)


* Set the **Origin** game object in the **FASinfo** script to the **Origin** child game object of the **Shop Floor**.

![Set origin FASInfo](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20fasinfo%20origin.gif)

* Set the number of workstations in the **Nw** variable of the **FASinfo** script

![Set number of workstations in FASInfo](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20fasinfo%20number%20of%20workstations.png)

* Insert the Geofences as a child game object of **FAS**, then place and resize them to the desired dimensions

![Insert geofences](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/insert%20geofences.gif)

They should be placed on or slightly above the floor/ground. You may have to change the height as well.
HINT: If you press **CONTROL + Shift** while simultaneously dragging the object towards the ground you will automatically stop once you are sufficiently near to the ground object.


* Insert the Workstation child game objects of **FAS**, place them onto (or slightly above) the ground, and scale them like you want them to be. The scaling of the workstations in **Sample JSPTA** provides good default values
* For each workstation game object, set the ID value in the Workstation to an integer starting from 1
* HINT: If you press **CONTROL + Shift** while simultaneously dragging the object towards the ground you will automatically stop once you are sufficiently near to the ground object.
* Add a custom NavMesh Obstacle to the Workstations to set the distance with which the agents will try to avoid collisions with workstations. Within our work, we used a **2x4x1.5** Obstacle with the Carve option enabled, and our workstations were scaled to **0.5x0.3x0.5**.
 
![Add NavMesh obstacle workstation.png](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/workstation%20-%20add%20navmesh%20obstacle.png)

![Configure NavMesh obstacle workstation.png](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/workstation%20-%20configure%20navmesh%20obstacle.png)

* Insert the delivery stations as child game objects of **FAS**. Assign each delivery station a unique positive integer ID starting from 1. 

![Configure delivery script](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20delivery%20script.png)

* Insert the products as child game objects of **FAS**. Assign each product a unique positive integer ID starting from 1.

![Configure product script](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20product%20script.png)

* Insert the AGVs as child game objects of FAS. Every AGV must have a unique ID starting with 0. You must reference, i.e. drag the **Multi Agent Controller** script in the **FAS** game object to the **controller** attribute of the AGVs within the **JSSP Multi Agent** that is attached to them.

![Insert and configure AGV](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/insert%20and%20configure%20agv.gif)

For each AGV, set the NavMesh properties for collison avoidance (quality, priority) properly. Especially focus on giving each agent a different priority for collision avoidance.

![Configure NavMesh agent (First)](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20navmesh%20agent.png)

![Configure NavMesh agent (Second)](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20navmesh%20agent%202.png)

* Adjust the input and output sizes of the network. Given a configuration with **n** products, **m** workstations and **k** agents, the input size and output size are **2n+2m(n+1)+k-1** and **n+1** respectively. Also, ensure that each AGV has the same Team ID.

![Configure RL agent](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/configure%20rl%20agent.png)

* Bake the Mesh, you can click on the FAS game object and bake in the inspector.

![Bake mesh (second)](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/bake%20mesh%202.png)

You have now successfully created a new layout. For reuse, it is recommended to save it as a **Scene**. If you want to save time and want to design a layout with multiple **FAS** game objects, for example, having the same design but just slight deviations like the seed, you can duplicate the FAS game objects. However, you always have to clear and rebake the mesh on the duplicated layouts.
