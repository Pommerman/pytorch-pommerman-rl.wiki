## Demo the model in your local laptop
```
cd pytorch-pommerman-rl
python enjoy.py --env-name PommeFFACompetitionFast-v0 --load-path ./trained_models/a2c/PommeFFACompetitionFast-v0.pt
```

## Configure the players in the code
```
cd pytorch-pommerman-rl/envs


# find the following code in pommerman.py and manual change the player number from 4 to 2 or vice versa
def make_env(config):
    training_agent = TrainingAgent()
    agent_list = [
        training_agent,
        pommerman.agents.SimpleAgent(),
        pommerman.agents.SimpleAgent(),
        pommerman.agents.SimpleAgent(),
    ]
```