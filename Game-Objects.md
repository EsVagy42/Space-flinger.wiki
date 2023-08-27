# Game Objects

The game object and collider struct is defined in `GameObject.c`.

Game objects use the collider struct for colliding.

## Checking for collision
Use the `checkCollision` function to check if two colliders collide.

## Game object functions
- updateGameObject
- accelerateGameObject
- applyDragToGameObject

## Setting sprites
Use the `setRotatedSprite` function.

## Moving the background
Use the `moveBackground` function.

## Note
`updateGameObject` and `moveBackground` require a reference to the player because they set the sprites and background position relative to the player.