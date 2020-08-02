This page is my development journal for my *The Battle of Cowshed* game

# 2020-07-27
* New repo
* New wiki
* Design document complete
* Terrain, hand shaped
* Props & buildings, hand placed.  Spent too much time leveling land for foundation
* Trees - still need gras
* Windmills
* Script to rotate windmill pinwheel
* Sunflowers - turn to face player, because giant sunflowers are creepy AF
* Chicks and hen chase player
* chicks and player follow terrain height. player kept tripping/stalling with when physics determined height

# 2020-07-28
* Study github pages so I can better host the games on pages and have an index

# 2020-07-29
* implement jslib library to access javascript LocalStorage from within unity
* intro: player walk into screen
* change horizontal movement from Input to fixed speed
*  
<details>
  <summary>CwCCowshed database</summary>
  
  #### Create database
     mysql -uroot -p
     create database cwc3;
     use cwc3;
     CREATE TABLE scores (
       id int(11) NOT NULL AUTO_INCREMENT,
       name varchar(24) NOT NULL,
       score int(11) NOT NULL,
       tombstone varchar(24) NULL,
       submission_date datetime DEFAULT current_timestamp(),
       PRIMARY KEY (id)
     );
     INSERT INTO scores VALUES (1,'Boxer',1,'I will work harder!','2020-07-29 00:00:00');
     GRANT INSERT, SELECT, UPDATE ON cwc3.scores TO 'cwc'@'localhost';
</details>

* [Aligning instantiated objects with terrain surface](https://medium.com/thefloatingpoint/ground-hugging-vehicles-in-unity-3d-50115f421005)

# 2020-07-30

* I should either: a) be more disciplined about updating this journal, and then use this information to more accurately describe commits, or b) commit every time I do anything significant. Probably b
* In the dev freestyle today, the guest used a coroutine to do the intro.  He also used return void.
## TODO:
### A
- [ ] fix jumping too low
- [x] player submit scores
- [x] sound
- [x] dirt fx
- [ ] avoid impossible obstacles
- [ ] make 2nd terrain segment
- [ ] implement gameplay on 2nd terrain progressively harder
### B
- [x] complete list of scores
- [x] report player's position in complete list of scores even if it's greater than 10
- [x] ok on highscores starts game
- [x] report score on GameOver
- [x] replace GameOver with HighScore when they get a high score
- [ ] test and implement using LocalStorage instead of player prefs for player name
- [x] increase sparkle rate on feedback button
- [x] add "ft" to next player
- [x] make player ft white
- [ ] implement shoot
- [ ] implement pick up food
- [x] pool obstacles instead of random invoker
- [x] control obstacles and other gameplay using gamestate instead of Time.scaleTime
- [x] destroy/deactivate obstacles
- [ ] try storing Pool implementation in a repo for reuse
- [ ] procedural billboards with slogans on 2nd terrain segment
- [x] Bonus 1 - random obstacles
- [x] Bonus 2 - double jump & tall obstacles
- [ ] Bonus 3 - Dash & double score during dash
- [x] Bonus 4 - Walk intro
- [x] Feature 3.4 - Sound effects
- [x] Feature 3.4 - Dirt particle effect
- [x] After dying, submit score. server returns 3 leaderboard rows: you and adjacent players
- [ ] first obstacle not on player's track
- [ ] initial obstacle placement too hard
- [ ] first obstacles too close to player
- [x] high scores button on game over doesn't work

- [ ] should skip high score if this isn't the highest score this session
- [ ] should report best personal score

# 2020-08-01
* Death/pre/post game scene control
* Don't destroy on load moved from GM to NetworkManager
* Particle direction notes
   - How do i make a narrower spray or find someway to display direction?
      - duplicate particle for playing
      - 1 increase lifetime (0.27 -> 2)
      - reduce gravity modifier: 2.35 ->0
      - increase duration: 1 -> 10
      - increase max particles: 22-222
      - increase simulation speed: 0.65 -> 5
      - rotation -60, 180, -90
* dirt fx
* sound: jump and crash
* fix on ground check

#2020-08-02
* Implementing the submit new high score panel  
  I'm reusing the panel code from AF, however I never refactored the code and it's too hacky. Components are are GameManager, the UIPanel, and Network Manager. It's a mess and I'm paying for it now.
    - GameManager.GameOver() - sets game state to SubmitHighScore
    - SetGameState(SubmitHighScore) - activates EnterNamePanel
    - EnterNamePanel.SubmitButton - Calls EnterNamePanel.OnSubmitHighScore()
    - EnterNamePanel.OnSubmitHighScore() - validates name, calsl NetworkManager.instance.SubmitScore(...), gm.SavePlayerName(), gm.OnHighScoresButton()
    - NetworkManager.Post(url) - executes a coroutine to submit the score via GET
* Save high score php works
* High score highlighting current player fixed
* Duplicate reported by highscore fixed
