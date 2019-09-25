Welcome to the pytorch-pommerman-rl wiki!

## Install Anaconda in GCP server
```
wget https://repo.continuum.io/archive/Anaconda3-2019.07-Linux-x86_64.sh
sh Anaconda3-2019.07-Linux-x86_64.sh
# enter yes to confirm the agreements and locations
````

## Clone playground and pytorch-pommerman-rl to the server
```
git clone https://github.com/MultiAgentLearning/playground.git
cd playground/
conda env create -f env.yml

cd ..
git clone https://github.com/Pommerman/pytorch-pommerman-rl.git
conda env update --file env.yml  --prune
conda activate pommerman
```

## Run the training script
```
cd pytorch-pommerman-rl
python main.py --use-gae --env-name PommeFFACompetitionFast-v0 --no-norm --seed 42 --algo a2c --lr-schedule 25000000 --no-vis
```

## Copy the trained model from GCP server to local laptop

```
# run it on your local laptop
scp -C -p pommerman:/data/pytorch-pommerman-rl/trained_models/a2c/PommeFFACompetitionFast-v0.pt ./trained_models/a2c/PommeFFACompetitionFast-v0.pt
```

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