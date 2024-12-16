There are many predefined layouts available under **Assets/Scenes**, however, if you want to create your own layout, you can follow the following steps:

* Open the **Sample JSPTA** scene under **Assets/Scenes**
* Delete all child game objects of **FAS**

![Delete Children](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/delete%20children.png)

* Prefabs can be found under **Assets/Prefabs**
* Insert a new Shop Floor as a child game object of FAS and resize it to the desired dimensions

![Insert shop floor](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/Insert%20shop%20floor.gif)

* The resizing of the dimensions of a game object can be performed in the following way:
* They appear slightly above the ground in the air by default, that’s not an issue

![Resize shop floor](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/resize%20shop%20floor.gif)

* Set the **Origin** game object in the **FASinfo** script to the **Origin** child game object of the **Shop Floor**.

![Set origin FASInfo](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20fasinfo%20origin.gif)

* Set the number of workstations in the **Nw** variable of the **FASinfo** script

![Set number of workstations in FASInfo](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20fasinfo%20number%20of%20workstations.png)

* Insert the Geofences as a child game object of **FAS**, then place and resize them to the desired dimensions

![Insert geofences](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/insert%20geofences.gif)

* Insert the workstations child game objects of **FAS**, place them onto the ground, and scale them like you want them to be. The scaling of the workstations in **Sample JSPTA** provides good default values
* HINT: If you press **CONTROL + Shift** while simultaneously dragging the object towards the ground you will automatically stop once you hit the ground

![Add NavMesh obstacle workstation.png](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/workstation%20-%20add%20navmesh%20obstacle.png)

![Configure NavMesh obstacle workstation.png](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/workstation%20-%20configure%20navmesh%20obstacle.png)

![Configure delivery script](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20delivery%20script.png)

![Configure product script](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20product%20script.png)

![Insert and configure AGV](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/insert%20and%20configure%20agv.gif)

![Configure NavMesh agent (First)](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20navmesh%20agent.png)

![Configure NavMesh agent (Second)](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20navmesh%20agent%202.png)

![Configure RL agent](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/configure%20rl%20agent.png)

![Bake mesh (first)](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/bake%20mesh.png)

![Bake mesh (second)](https://github.com/aymengan/EDT_JSPTA/blob/dev/docs/media/bake%20mesh%202.png)

