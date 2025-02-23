# Player

## Movement

**Move** [Done]

Move the player horizontally with a bit of smoothing. Turns the player when moving towards the opposite direction the player is facing.

**Jump** [Done]

Jumps up to a certain height. Jump cut if the jump button is released. The player has more movement smoothing in the air.

**Dash** [Done]

Press the dash button to dash towards the direction the player is facing for a short amount of time. The player is invincible during and shortly after the dash. Needs a cooldown before dashing again.

**Wall slide** [Done]

If the player is touching a wall and falling down, it'll slowly slide down the wall.

**Wall jump** [Done]

If the player is sliding on a wall, it can jump from the wall.

**Looking Up/Down**

Holding the up/down button for a second while standing still makes the player look up/down. Moves the camera up/down to see further. Canceled if the player moves, jumps, or does anything else. Moving does not reset the button hold timer, so the player can immediately look up again if it moves, as long as the button is held down.


## Combat

**Ground Attack** [Done]

Press an attack button to attack. It damages all enemies in range. The player moves forward a bit if attacking on the ground, and cannot move or turn until the attack is finished. It should not move the player off an edge.

**Up Attack** [Done]

Up button + attack button, slashes upwards, damages all enemies in range.

**Down Attack** [Done]

Down button + attack button, slashes downwards, damage all enemies in range.

**Air Attack**

Press an attack button in midair performs an air attack. It is similar to a ground attack, but is shorter and does not move the player horizontally. The player can move freely during the air attack. If the player hits any enemy, it stays in the air for a little bit.

**Air Up Attack**


**Air Down Attack**


**Default Charged Attack** [Done]

Holds and releases the attack button to perform a heavy attack. The player moves forward and performs an attack with a much longer range. The player cannot move or turn until the attack is finished.

**Up Charged Attack**

Holds and releases the attack button while holding the up button to perform an upward heavy attack. Launches enemies up in the air. The player cannot move or turn until the attack is finished.

**Down Charged Attack**

Holds and releases the attack button while holding the down button to perform a downward heavy attack. Drops any enemy in the air to the ground. The player cannot move or turn until the attack is finished.

**Blocking**

Holds the block button to block. An enemy attack from the front will not damage the player when blocking.

**Parrying**

Clicks the block button to parry. Stuns any parried enemy and makes the player's next attack stronger.

**Player Knockback**

Cancels all current player movement and knocks the player towards a set direction.

**Damage**

Decrease player health. It may or may not come with knockback.

## Insert Title

**Health** [In Progress]

An integer number that defaults to 100. Decreases when taking damage and increases when healed. The player dies if it drops to 0. Slowly regenerates when the player is out of combat.

**Stamina**

An integer number that defaults to 100. Decreases from dashing, blocking, and heavy attacks. Increases slowly when not performing any action that takes stamina.

**Sitting** [In Progress]

Togglable with a button. Canceled if the player performs any action or takes damage. The player regenerates health and stamina slightly faster when sitting.

**Campfire**

Checkpoints where players can respawn. Regenerates player health and stamina quickly if the player sits near a campfire. 

**Altar**

Checkpoint and fast travel.