It is recommended to always follow these steps before training or evaluating on a JSPTR configuration:

* Set the speed of the AGVs in the **FASInfo** script of the **FAS** game object. Don’t set it in the AGV game objects. This will have no effect. All AGVs get the speed value from **FASinfo** centrally, to avoid having to set the same value for every AGV repeatedly, every global setting in **FASinfo** takes priority over every local setting.

![Set speed macontroller](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/macontroller%20configure%20speed.png)

* Rebake the NavMesh within each **FAS** game object as introduced in the last step of the [layout design process](https://github.com/aymengan/EDT_JSPTA/wiki/Design-and-Customization)

* If you want to train faster using higher timescales **(>1)**, you can set the time scale under **Edit/Project Settings/Time/Time Scale**

![Set time scale](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/set%20time%20scale.png)

* Keep in mind, that if you train using higher timescales we cannot use **NavMesh** directly for position updates anymore. Instead, we have to take the  **NavMesh** path and update the position according to the path and the time that has passed manually. To do that, you have to enable **Training Mode** under **FASinfo** for **_every_ FAS layout**.

![Training mode](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/set%20training%20mode.png)

* Alternatively, you can also pass the time scale as a parameter. However, don't forget to manually enable **Training Mode**, whenever you are using a timescale **(>1)**.

* If you are using multiple duplicated FAS layouts, make sure that all AGVs within a FAS layout share the same **Team Id**. However, agents belonging to different FAS layouts should have a different **Team Id**.