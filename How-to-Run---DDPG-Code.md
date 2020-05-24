This is an implementation of Deep Deterministic Policy Gradients (DDPG) network using pyTorch.
See [https://arxiv.org/abs/1509.02971](https://arxiv.org/abs/1509.02971) for algorithm details.

@author: Anjukan Kathirgamanathan 2020 (k.anjukan@gmail.com) 

Based on code from Mike Richardson (https://github.com/xkiwilabs/Multi-Agent-DDPG-using-PTtorch-and-ML-Agents)
Implementation here was for Unity Tennis environment.

## Instructions for using the Algorithms

### Training the Policy

Done using [`train_DDPG.py`](https://github.com/anjukan/CityLearn/blob/master/train_DDPG.py)

1. Specify the CityLearn environment (climate zone, building attributes, weather file, solar profile, building state actions, building ids, objective function).
2. Specify training parameters such as the number of episodes to run in `train_DDPG.py`.
2. Specify training parameters in [`agent_DDPG.py`](https://github.com/anjukan/CityLearn/blob/master/agent_DDPG.py) such as batch size, replay memory size, learning rate etc.
3. Run `train_DDPG.py`. Policy will be saved to the current working directory.
4. The results of the run are saved to test_results.csv and the behaviour of the agents can be inspected using 'train.jpg' which plots the controller actions as well as other variables such as total power consumption and storage SoC.
