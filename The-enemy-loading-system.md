**WIP**
# The enemy loading system

Enemies arrive in **waves**. Each wave has an allocated time to beat it. If the wave is not beaten under that time, the enemies destroy without giving points. If the player beats all the enemies before the countdown ends, the next wave appears, and the player gets bonus points for enemies destroyed while the countdown of the previous frame didn't reach 0.

## The waves
The waves are held in a struct. That contains:
- the array of functions that are responsible for loading enemies for the current wave
- the enemy timer: this is the time difference between loading enemies
- the maximum time for destroying all the enemies in the current wave