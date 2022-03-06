# Page content
* [Narrative structure](https://github.com/xGauss05/OwoGamesProject1/wiki/Design#narrative-structure)
* [Gameplay](https://github.com/xGauss05/OwoGamesProject1/wiki/Design#gameplay)
* [Analysis of the first level](https://github.com/xGauss05/OwoGamesProject1/wiki/Design#analysis-of-the-first-level)
* [Controls](https://github.com/xGauss05/OwoGamesProject1/wiki/Design#controls)
# Narrative structure

An unnamed rebel leader is working to free the country from the cruel domination of the king, when he secretly lands on the shore of the island that is the country, he finds the king’s military waiting to attack. After this attack, he goes on to attack the fortress, destroy the coal mine, overthrow the capitol and capture the palace, all while shooting the king’s men and saving hostages, after getting to the king and defeating him, the king escapes in a boat. With the country liberated from the king’s domination, the rebel leader is promoted to general as recognition. In the original version in Japanese, the game is set in Cuba during the revolution, the rebel leaders are Che Guevara and Fidel Castro (player 2) and the king is the dictator Fulgencio Batista.


<img src="https://user-images.githubusercontent.com/57706173/156798940-fe90e1f9-b200-4efe-988b-8adde600af13.jpg" width="500" height="300">

# Gameplay
### Player
The player's basic interaction with the level is pretty simple, with the main gameplay interest being trying to stay alive to keep using the different powerups.

Its movement consists in an 8 axis movement as well as an 8 axis rotation, allowing the player to aim. The player is also equipped with a little submachine gun with virtually unlimited ammo, and fifty grenades per life.

The game, being run on an arcade machine, needed of the insertion of coins to be played, so the player's lifes were based on a token system as well. Basically, if a bullet or any other "agressive element" hits you, you die and lose a life, with a token giving you as much as 3 lifes. Lifes are stackable, so you coud keep inserting tokens until you stack up a maximum of 13 lifes at a time.

When dying, your character will respawn being invulnerable for five seconds. An interesting note is that when respawning, the character will come from the bottom of the screen and advance until the point on the screen (vertically) where it has died. While advancing, any input given by the user will be ignored, again, until the character reaches the point where it has died.

### Powerups
There are three types of powerups in the first level.

* Heavy rifle
  - The heavy rifle is the most common powerup always being dropped by the red soldiers. It shoots large bullets which can go through enemies, killing more than one at once and which are also capable of destroying barricades and other blocking alements as well as tanks

* Flamethrower
  - The flamethrower is a powerup only dropped by specific red soldiers scripted to do so. It is an upgraded version of the heavy rifle, having a larger effect area and setting enemies on fire, but sharing the same principles.

* Tank
  - You can find tanks scattered across the different levels with an "IN" text on them prompting you to get in. While inside of the tank, you can shoot different projectiles depending on the current weapon you have equipped. When having any of the two powerups equipped you will shoot any of the projectiles you would shoot normally, but in case of having none, you will shoot a projectile which explodes on impact. The main feature of the tank though, is that it gives you invulnerability to normal shots, only being destroyed if a grenade or bigger projectile hits you, or if you run out of fuel, whith a little fuel bar appearing the moment you enter the tank. This bar consists of 20 "fuel points" which, in total, last 40 seconds. You have ways of fueling the tank up or reloading its ammo though, picking up a weapon powerup will refill all of your fuel and will give you 50 powerup bullets and 50 normal projectiles when the powerup ones run out. You can also rescue hostages, which will fill your current's weapon ammo as well, but will only refill three fuel points on the bar.

All of the powerups have an inital and maximum ammo of 50 and are lost upon death.

### Enemies

| Name | Description | Image |
| ---- | ----------- | ----- |
| Scouts | These are the first enemies you can find. These enemies only come to “spot you” and then leave. They do not shoot and they can’t harm you.              | Image |
| Tacklers | These enemies come from the top of the screen and will push towards the bottom no matter what. They do not shoot or throw grenades.| Image |
| Barricade Bombers | They stay behind a barricade or in a trench and throw grenades at a regular interval of time.| Image |
| Red Soldiers | They stay crouched in place shooting bursts of three bullets. No grenades. Drop a heavy rifle when killed.| Image |
| Riflemen | (Embestida, stay, leave o sorpresa) | Image |
| Barricade placer | Goes right to left of the screen in a loop placing barricades until killed. | Image |
| Tank (Enemy) | Green soldiers can get into a tank if this is empty, although rare. When defeated, the soldiers will die and the tank will be free for the player to use again. The most common tanks are the ones scripted to spawn with a soldier already inside, the orange ones. When destroyed, the soldiers will exit the tanks and shoot one burst before leaving. | Image |
| Bush | Appear from the bushes and shoot towards the player without moving. | Image |
| Laid Down | Lays on the ground shooting bursts of three bullets in three directions forming a cone (9 total). As it is laid on the ground, you can’t shoot them, the only way of killing them is with a grenade. | Image |
| Mortar | Sits in one place not moving but launching projectile bombs towards the player. | Image |
| Airplane + Parachuter | This is the rarest enemy in the first level. There is a small chance that an airplane passes by dropping a parachuter. The parachuter will throw grenades while falling, and will shoot once it gets to the ground. | Image |
| Truck | In a specific point of the level appears from right to left, stopping to drop enemies and leaves. Does this in a loop until destroyed. | Image |
| Commander (Boss Phase 1)| First phase of the boss. A commander approaches surrounded by four soldiers, two throwing grenades and two shooting. If a soldier is killed it will be replaced by another one coming from the sides of the level. The commander itself can not be killed, but rather you must kill a certain amount of soldiers (31) in order to move to the text phase. | Image |
| Helicopter (Boss phase 2) | Second phase of the boss. The commander retires and a helicopter appears instead. This helicopter will shoot rounds of one missile in three directions (3 total) in the direction of the player, while moving back and forth and right to left on the screen in order to be harder to hit and chase the player at the same time. The helicopter will also spawn soldiers in groups of two followed by a single one during the fight. In order to defeat the helicopter you must hit it 40 times with the small bullets, although it will change to a “bloody” version of itself once you have hit it 36 times. | Image |

### Level Props
- Barricades
- Trenches
- Water

# Analysis of the first level
The first level of Guerrilla War is called 'Farm', where as the name says, it is located in a farming location.
On this level this will count as the tutorial level because in terms of difficulty it is the one that shows you every game mechanic of the videogame.
Basically, this level is just a straight line until the end where you fight a boss level.
By analyzing the first level of Guerrilla War, we can find:

- Green soldiers, which are the common enemies from the videogame, will shoot the player if nearby. There are 3 types of green soldiers. The ones that shoot a pattern of 3 bullets in a line, the ones that shoot a pattern of 3 bullets in a cone, the ones that throw grenades, the ones who use a mortar to attack the player and the one who puts barricades to defend themselves.

- Red soldiers whenever they're killed, they drop a firearm that if the player manages to get it, he will obtain a weapon power-up that drastically increases the player's firepower. Has limited ammunition (50 shots).

- Yellow tanks appear by the middle-end of the level. They can't be killed by regular shots and the only way to defeat them is by throwing a grenade at them or by having a weapon power-up.

- There are also landmines around the middle part of the map. They are easy to identify because they flicker continuously.

- In a part of the 1st level, there's a tank that the player can ride in order to gain a huge firepower that acts as a weapon power-up. Below the screen also appears the tank's health bar that decreases when he gets hit or shoots its cannon. After the health bar is empty, the player will automatically eject from it and after some seconds it will explode. Enemies can also operate these tanks. There is also a second rideable tank by the end of the level.

- Around the game map, there are people that are tied up in a pole. Your objective is to approach them in order to save them and obtain 1000 score points. If you had previously picked up a weapon power up, it will refill its ammunition. If a bullet, shot by the enemy or by the player hits any of these hostages, you will automatically lose 500 score points.

- By the end of the map, there is a boss that has 2 phases. The first phase is a soldier wearing a leather jacket that will continuously move side to side and stop for a while. Meanwhile, 4 green soldiers will follow its pattern and also block any incoming bullets from the player. Whenever they stop moving, green soldiers will shoot at the player. If a green soldier is defeated, another one will appear to replace him. After the 1st phase is done, the boss will escape and a helicopter appears on screen, which starts the 2nd phase of the boss fight. Its shooting pattern is by shooting 3 missiles in a cone that explode after a few seconds.

When the boss of the level is defeated, the level concludes and the 2nd level will start.

![146px-Guerrilla_War_-_ARC_-_Map_-_1_-_Farm](https://user-images.githubusercontent.com/57706173/156799216-31074c87-baa5-4722-8409-5add2aee5962.png)

# Controls

The original arcade version of the game worked with a directional, rotary joystick. Your character moved with the 8 directions of the joystick, and rotated with the rotary joystick. The machine also had two buttons, a yellow button to fire the gun you are holding and a black button to fire granades and getting in and out of the tank. On the NES version, due to limitations of the controller, the movement goes with the direction of the character. 

<img src="https://user-images.githubusercontent.com/57706173/156799552-1c83a67a-c692-46b4-8d0f-00dc1f9a8a4e.jpg" width="500" height="300">

From the above picture, we can see that the controls from Guerrilla War are pretty much straight-forward.
The black button where it says grenade, basically throws a grenade at the direction where the player is looking.
The white button where it says fire makes the player able to shoot his weapon at the direction where the player is looking.
And then, there is the joystick which enables player movement but with an addition: the rotary joystick which enables to rotate the player in all 8 directions.

![Captura de pantalla 2022-03-06 160542](https://user-images.githubusercontent.com/57706173/156928982-3bfa2cd3-95f2-4041-b68c-8cae723a32c7.png)

In our game, we will use the following controls to make it as comfortable as possible:
| Key | Description |
| :----: | :-----------: | 
| <code>W</code> | Up movement | 
| <code>A</code> | Left movement | 
| <code>S</code> | Down movement | 
| <code>D</code> | Right movement | 
| <code>UP</code> | Face up | 
|<code>DOWN</code> | Face down | 
| <code>LEFT</code> | Face left | 
| <code>RIGHT</code> | Face right | 
| <code>E</code> | Throw grenade | 
| <code>SPACEBAR</code> | Shoot / Interact |

***

Click [here](https://github.com/xGauss05/OwoGamesProject1/wiki/Design/_edit#page-content) to go *Up*.

Click [here](https://github.com/xGauss05/OwoGamesProject1/wiki) to go *Home*.
