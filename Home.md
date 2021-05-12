# Intelligent agents for basic games


Just a fun run, creating some basic (retro) games and intelligent agents to play them. Will be creating all of the AI-side from scratch.

Pygame is used in creating the game environment. Tensorflow, PyTorch and SKLearn not allowed!

Going to do these games... (tentative):
  - Flappy bird
  - Minesweeper
  - Breakout
  - Snake
  - Tetris
  - Pac-Man
  - Space Invaders

...using these kinds of agents (tentative):
  - Genetic algorithm
  - ANN with backpropagation
  - Q-learning
  - NEAT
  - CNN with only using the screen as input

![Overview of the simulation](https://github.com/hakosaj/PygameAI/blob/master/flappy/gena.JPG) Flappy bird and genetic algorithms
## Getting Started

Clone this and install requirements from requirements.txt.

Then navigate to folder and voilá!



## Using the software

- [Flappy bird](https://github.com/hakosaj/PygameAI/wiki/Flappy-bird)
- [Tetris](https://github.com/hakosaj/PygameAI/wiki/Tetris)
- [Snake](https://github.com/hakosaj/PygameAI/wiki/Snake)



## Status and steps: currently phase I is ready, phase II coming later!

### General
  - Real documentation. File contents, functions, a few words on the algorithms etc.
  - Statistical tests for results

### Flappy
  
  **After phase 1:**
  - Implement the Deep-Q CNN http://cs231n.stanford.edu/reports/2016/pdfs/111_Report.
  - File selection based on argument
  - Update Q-learning reward scheme so it converges better
  - Some sorta ANN (perceptron with 4 inputs and 2 outputs?)
 
### Breakout

  **After phase 1:**
  - Fix the issues with ball+block collisions
  - Implement Deep-Q CNN á lá DeepMind

### Snake

  **After phase 1:**
  - Shortcuts in Hamiltonian AI
  - Deep Neural Net-AI
  
### Tetris

  **After phase 1:**
  - Statistical tests for the parameters and their evolution
  - This one does not do cliffhangers
  - No direct interfacing, get all data from the screen as a player would?
  - Parameter convergence plots


Minesweeper, Pac-Man, Space Invaders and Breakout in phase 2


## Authors

* **Jussi Hakosalo [hakosaj](https://github.com/hakosaj)** - *All of it* 



## License

This project is licensed under the MIT License 
