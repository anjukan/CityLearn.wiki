This is an implementation of Deep Distributed Distributional Deterministic Policy Gradients (D4PG) network using Tensorflow.
See [https://arxiv.org/pdf/1804.08617.pdf](https://arxiv.org/pdf/1804.08617.pdf) for algorithm details.

@author: Anjukan Kathirgamanathan 2020 (k.anjukan@gmail.com) 

Based and modified from code by Mark Sinton at [https://github.com/msinto93/D4PG](https://github.com/msinto93/D4PG).

## Instructions for using the Algorithms

### Training the Policy

Done using [`train.py`](https://github.com/anjukan/CityLearn/blob/master/train.py)

1. Specify the CityLearn environment (climate zone, building attributes, weather file, solar profile, building state actions, building ids, objective function).
2. Specify training parameters in `train_params` class in [`agent_D4PG.py`](https://github.com/anjukan/CityLearn/blob/master/agent_D4PG.py) such as batch size, number of training steps, replay memory size, number of distributed agents to run simultaneously etc.
3. Run `train.py`. Policy will be saved to `ckpts` folder.

### Testing the Agent/Policy

Done using [`main.py`](https://github.com/anjukan/CityLearn/blob/master/main.py)

1. Specify the CityLearn environment (climate zone, building attributes, weather file, solar profile, building state actions, building ids, objective function).
2. Specify the policy to be used in `play_params` class in `agent_D4PG.py` file under `CKPT_FILE`. If 'None', the latest checkpoint file in the `ckpts` folder will be used.
3. Run `main.py`. Results will be saved to [`test_results.csv`](https://github.com/anjukan/CityLearn/blob/master/test_results.csv).
