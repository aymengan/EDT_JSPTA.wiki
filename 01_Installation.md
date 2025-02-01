This repository contains an Experimental Digital Twin (EDT) of a Job Shop with Transportation Agents (JSPTA) present in flexible manufacturing systems. Prior knowledge of the use of Unity is recommended.
The following software is required:
- [Unity Editor 2021.3.9f1](https://unity.com/)
- [Unity ML-Agents Toolkit](https://github.com/Unity-Technologies/ml-agents)

# Unity
* Unity is used as a simulation environment for our project.
* Download the [Unity Hub](https://unity.com/de/unity-hub) and open the **Environment** folder using it. The **Unity Hub** will automatically recommend you a suggested version and guide you toward a successful installation.
* There will be compilation issues, since additional Unity packages must be downloaded inside the Editor. You can ignore them and open the project anyway. After installing the packages below, the errors will disappear.
  - com.unity.ml-agents
  - com.unity.feature.development
  - com.unity.ai.navigation (might not be needed if you decide to work with a more recent Unity version)
  - com.unity.recorder
  - com.unity.visualscripting

# Unity ML-Agents
* To use Unity as a simulation environment for training Reinforcement Learning (RL) agents, the installation of the Python package **_mlagents-learn_** is required. The Python package **_mlagents-learn_** processes the state-action-reward-state information and trains a policy that, given a state, maximizes the estimated cumulated reward over time.
1. Check which Python versions are supported by the newest version of [ML-Agents](https://pypi.org/project/mlagents/)
2. Check which Python versions are supported by the newest version of [PyTorch](https://pytorch.org/get-started/locally/)
2. Create a Conda environment with a supported Python version
3. Install [PyTorch](https://pytorch.org/get-started/locally/) in the environment. For GPU support during training, choose the CUDA version.
4. Install [ML-Agents](https://pypi.org/project/mlagents/)
5. You can check whether CUDA availability is present using:

```python
import torch
print(torch.cuda.is_available())
```

* When you open the project in the Unity Editor for the first time, install the **ML Agents** plugin using the Unity package manager.