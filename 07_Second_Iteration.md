![Second Iteration Overview](https://github.com/aymengan/EDT_JSPTA/blob/main/docs/media/Second%20Iteration%20Overview.png)


## Overview
In the second iteration, several changes have been introduced; these are:
- [Masking](https://unity-technologies.github.io/ml-agents/Learning-Environment-Design-Agents/#masking-discrete-actions)
- Allowing to specify the number of episodes to run, in advance, and stopping automatically
- Setting several parameters centrally

### Masking
No [masking](https://unity-technologies.github.io/ml-agents/Learning-Environment-Design-Agents/#masking-discrete-actions) was used in the first iteration. Instead, whenever the policy network outputted an illegitimate action, e.g., a product, it was retriggered until a legitimate action was selected. Thus, the policy network had to learn which actions were permitted and which were not to maximize reward. However, if the masking option is enabled during training and evaluation, the permissible actions are passed to the policy network, allowing for better results and faster training convergence.

### Setting the amount of evaluation episodes
In the first iteration, triggering the end of the evaluation process manually until enough samples had been generated was necessary. In the second iteration, the number of episodes to evaluate can be specified beforehand. Once the required number has been reached, the process terminates automatically.


### Setting parameters centrally
As illustrated in the wiki pages concerning the first iteration, many parameters had to be set in multiple places, which introduced the potential for errors and increased manual labor. All parameters indicated in the figure can and must be set centrally only once in the **Schedule** object. The values will then be passed down to all entities depending on them. Setting them anywhere else has no effect, as they will be overwritten with the values centrally set in the **Schedule** object.
