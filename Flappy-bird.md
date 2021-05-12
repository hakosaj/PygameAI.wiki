
### Flappy

For Flappy bird, the command is

`python main.py [algorithm] [loadfile]`

The `algorithm` options are
  - empty for normal flappy bird
  - `GA` for genetic algorithm
  - `Q` for Q-learning

To load a Q-learning Q-matrix training snapshot, use the "loadfile"-argument to specify the snapshot.

Simpler way is to use the specified files separately:
- `gaflappy.py` for GA
- `manual.py` for normal
- `qflappy.py` for Q learning


