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