# Artificial Intelligence
![Behavorial Tree](https://snag.gy/8WB27z.jpg)


The AI of the game have been developed to create a versatile and smart enemy. Our objective was to make the AI enemies as sneaky as possible so that it could be a real challenge to find them and kill them.

There are two kinds of AI in the game, the first one is very simple and just chase the player when nearby (melee only).
The other AI is very complex and is endowed with a sight perception that grants the ability to see enemies and take actions according to its sight. Thanks to this perception the AI can be divided in two parts, enemy in sight and no enemy in sight.



## No Enemy in sight
When no nearby enemy is seen the AI just kind of patrols the area around.

![BT no enemy](https://snag.gy/qcztw2.jpg)

## Enemy in sight
When there is an enemy in sight there are several things it can do depending on a set of variables.

![BT Enemy in sight](https://snag.gy/3X6Bcr.jpg)

### 1. Under Attack
In case the AI character is under attack, it will go 'All in'. It fights until it dies or until it loses sight of the enemy. The melee character will just chase the player and attack when nearby. The ranged enemy will attack and move to a random very close place around him, so that hitting him is much more difficult than it would be in case he stand still. It is some kind of 'shoot and dodge'.
Lower priority options get aborted when this variable changes, meaning this is always the behavior when the AI is under attack.

![](https://snag.gy/LvejZS.jpg)

### 2. Being Seen
In case the enemy is looking at the AI character (or about to), the AI crouches in the expectation to remain unseen by the enemy. This was not implemented and the models would need some camouflage like foliage in the armor or something similar. It is present in the AI Behavior Tree but its value nevers changes to true.
Lower priority options get aborted when this variable changes, meaning every time we are not being attacked and have the enemy looking at us, we crouch.

![](https://snag.gy/lB75Lx.jpg)

### 3. Melee Attack
In the last case the AI attack. In case the AI is controlling a melee character, it moves directly to the player and then perform a special attack (note that if player ear the AI and turns, it will be on sight so it will crouch until player looks other way or attack).

![](https://snag.gy/hnN2eC.jpg)

### 4. Ranged Attack
In case of a ranged character the AI shoots a ranged attack (which was not implemented ingame but its present in the behavioral tree), then performs an EQSquery to find nearby hiding spots that are not visible to the player and moves to the best of them (the one closer to us and farest from the player). In case the player is not visible, it waits 5 seconds and then goes back to the last spot where it attacked the player. During the return if we see the player the movement to the last spot gets aborted and the Behavioral Tree is run again (meaning we will attack again and hide). (note that in any moment the player is about to look to us, we crouch)

![](https://snag.gy/rzZIgo.jpg)
