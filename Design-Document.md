![Banner](https://github.com/jimu/CwCCowshed/blob/master/www/images/banner.png?raw=true)
# Cowshed - Design Document
## Summary
You play Mr. Jones, owner of Manor Farm in this side-scroller game.  Mr. Jones has lost the battle of Cowshed and is retreating from Manor Farm all the while being chased by his newly-free animals.  He must jump to avoid obstacles and projectiles coming from the farm animals pursuing him from the left side of the screen.  If he's hit, or trips on an obstacle, he will be slowed and the animals will close the distance to him.  If and when they catch him, it's game over.

The theme is a follow up to the Create with Code Unit 2 Project:
<p align=center>
<a href=https://www.jimu.net/CwCAnimalFarm/index.html><img src=https://github.com/jimu/gh-pages/blob/master/images/play_af1.png?raw=true></a><br>
Source on <a href=https://github.com/jimu/CwCAnimalFarm)>Github</a></p>

A follow-up to the game could be the pursuit of Squealer by the dogs after Napoleon seizes control.

Two possible game endings:
1. Endless/Arcade: The game gets progressively harder until you lose.  Supports high score competition
2. Story: You can reach the end of the stage, win, and progress to the next stage.

## Project Concept

### Player Control
* You control a human 3D avatar in this side view game using space to jump and WASD/Arrow keys to move around the screen.
* Optionally, mouse controls aiming at projectiles/pursuers
* Left button fires.
* Switch food (ammo) with 1-2-3 keys

### Basic Gameplay
* Animals appear from the left side of the screen
* Crows fly in from the right side and drop eggs on player
* Fed animals fall back
* Hungry animals move faster
* Player must avoid contact with animals

### Sound and Effects
* Background wind and farm noises
* Food firing
* Animal angry noises
* Animal fed
* Particle effects when player trips or contacts animal or feeds animal

### Mechanics
* Tripping closes the distance between running player and animals
* Dash powerup
* Ammo powerup
* Fire food at birds/animals
* Background objects scroll past player in a paralax layers
* Large objects have graffiti pained on them. The graffiti gets progressively darker in alignment with the book.  Commandments are defaced with progressively more corrupt messages
* Players pass markers indicating the best distance of other players
* An indicator tells the player how far behind he is from the next best player

### User Interface
Game screen:
* Ammo counts
* Current Distance / Max distance


#### Screens
* Title screen
* Game over screen
* Enter your initials screen for high score
* High score screen
* Start game - type screen (single player, multiplayer)

## Timeline
2020-07-27 Design document  
2020-07-28 Primitives  
2020-07-29 Game Assets  
2020-07-30 High Scores  
2020-07-31 Custom Assets and Graphics  
2020-08-01 Multiplayer  
2020-08-02 Play testing  
2020-08-03 Release  

### Optional Features
* Multi-player
* Achievements
* Boss near end of stage

### Target Audience
* Indie game fans
* Ages 8-40

### Target Platforms
* Windows PC
* WebGL/Github/Google hosting
* Newgrounds

## Setting & Culture
* Game assets will have a 1930 communism ascetic. Reds and gold color scheme
* Animal farm quotes will appear in-game as graffiti and interstitial screens
* Fat pig boss

## Mockup Screen
![mockup](https://github.com/jimu/gh-pages/blob/master/images/af2_mockup.png?raw=true)