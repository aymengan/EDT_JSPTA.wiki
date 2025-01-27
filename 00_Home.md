# Code for "Experimental Digital Twin for Job Shops with Transportation Agents" (EDT for JSPTA)
[[Full Paper]](PLACEHOLDER)

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Movable%20Camera%20(2).PNG"/>
</p>

## Introduction

Production scheduling in multi-stage manufacturing environments is subject to combinatorial optimization problems, such as the Job Shop Problem (JSP). The transportation of materials when assigned to mobile agents, such as Automated Guided Vehicles (AGVs), results in a Job Shop Problem with Transportation Agents (JSPTA). The transportation tasks require routing the AGVs within the physical space of the production environment. Efficient scheduling of production and material flow is thus crucial to enable flexible manufacturing systems.

Neural combinatorial optimization has evolved to solve combinatorial optimization problems using deep Reinforcement Learning (RL). The key aim is to learn robust heuristics that tackle the trade-off of optimality versus time complexity and scale better to dynamic changes in the problem. The present simulation environments used to train RL agents for solving the JSPTA lack accessibility (e.g. use of proprietary software), configurability (e.g. changing shop floor layout), and extendability (e.g. implementing other RL methods).

This research aims to address this gap by designing an Experimental Digital Twin (EDT) for the JSPTA. It represents an RL environment that considers the physical space for the execution of production jobs with transportation agents. We created our EDT using a simulation tool selected based on requirement analysis and tested it with a customized state-of-the-art neural combinatorial approach against two common Priority Dispatching Rules (PDRs).

With a focus on the makespan, our findings reveal that the neural combinatorial approach outperformed the other PDRs, even when tested on unseen shop floor layouts. Furthermore, our results call for further investigation of multi-agent collaboration and layout optimization. Our EDT is a first step towards creating self-adaptive manufacturing systems and testing potential optimization scenarios before transferring them to real-world applications.

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Layout%203.gif" width="600" height="340"/>
</p>

## Usage

The repository includes one sample of the JSPTA configurations used within the original work. The configuration is refered to as 6x3x2_L3, meaning the third layout configuration of the JSPTA problem with 6 jobs, 3 workstations and 2 agents. To implement costum configurations please refer to [Desing and Customization](#dc). 

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Direct%20Play.PNG"/>
</p>

The repository comes with already trained agents for the JSPTA, you can directly press play to see how the agents solve the JSPTA problem. Within the FAS GameObject under the FASInfo script the user can change the random seeds used for the creation of the JSP problem. The jobs of the JSP are created using an analogous method to the [Taillard](http://dx.doi.org/10.1016/0377-2217(93)90182-M) benchmarks. Consequently, there are two seeds, the job seed and the machine seed. These agents were trained with a job seed of 100 and a machine seed of 150. For more information about the underlying behaviors of the environment please refer to the [original paper](#og). 

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Random%20Seeds.PNG"/>
</p>

The environment comes with 2 implemented Priority Dispatching Rules (PDRs); Longest Processing Time (LPT) and Shortest Processing Time (SPT). They can be toggled on and off within the AGV GameObjects. Multiple AGVs within the system can use different heuristics or trained networks. 

<p align="center">
   <img src="https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Behavior%20Types.PNG"/>
</p>

Note: when using Heuristics and manual control be sure to change the AGV GameObject Behavior Parameters:Behavior Type to "Heuristic Only"