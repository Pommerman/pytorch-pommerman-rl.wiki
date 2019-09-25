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
python main.py --use-gae --env-name PommeFFACompetitionFast-v0 --no-norm --seed 42 --algo a2c --lr-schedule 25000000 --no-vis
```
