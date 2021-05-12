
### Tetris

The Tetris operates with a 4-parameter vector that govern the agent's behaviour. The program itself can be ran in several different ways. There are two modes for this, visual or nonvisual mode. The nonvisual mode is used for parallerising the genetic algorithm when finding parameters.

Whenever the heuristic agent is playing the game, constant `multi` from `constants.py` dictates whether or not the actual heuristic parallelises the finding of a following move. The default version is doing it. 


The current weightings are able to do at least some hours of continuous gameplay. Hard to tell if a perfect agent will ever be possible?


For Tetris, the command is either

`python tetris.py [control]`

The `[control]` options are
  - `manual` for a normal Tetris game
  - `auto` for playing the game with the heuristic agent with predetermined parameters


To run the parameter-finding GA, use

`python GA.py`

To utilise a faster, nonvisual parallel implementation of the parameter finding algorithm, change

`visual` from `constants.py` to `False`,

and use the command

`python MCGA.py`


The aforementioned uses increasing block amounts and decreasing population sizes.


!!WARNING!!

This takes a LOT of time, there's still work to be done regarding the performance.

!!WARNING!!


My Tetris algorithm is modelled after [Yiyuan Lee](https://codemyroad.wordpress.com/2013/04/14/tetris-ai-the-near-perfect-player/)
