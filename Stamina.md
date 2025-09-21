This datapack introduces a customized implementation of a stamina system, which completely replaces the hunger. Main display replaces the hunger bar and occupies around 2/3 of its width.

Main Mechanics:
* Sprinting consumes 1 stamina every tick or 20 stamina a second.
  * Jumping while sprinting consumes additional 30 stamina.
* Dealing damage to any entity consumes [200/(attack speed)] stamina.
* Blocking an attack with a shield consumes 140 stamina.
* 3 stamina is restored every tick while not sprinting.
* Running out of stamina causes player to lose 50% movement speed, become unable to jump and attack for x seconds.
  * The time it takes for player to recover from losing all stamina is based on the movement efficiency attribute, following the formula:
    * (1-(movement efficiency))*100
* Player's max stamina is determined based on their movement efficiency attribute following the formula:
  * ((movement efficiency)*1600)+100
* Each player begins with 0.25 movement efficiency, which can be increased by leveling up.

<img width="735" height="170" alt="image" src="https://github.com/user-attachments/assets/5e0b43c3-c904-4cd3-b8a1-073d211ff9bd" />

_The stamina bar shown on top right side of the hotbar._