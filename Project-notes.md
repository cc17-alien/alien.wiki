_Last update: 2021-03-02_

Ideas:

- Register anything as a tourist destination
  - Take a picture of your backyard, register to app with a location
  - It bit too much like Truck Stop
- Play music together over app
  - Practice together in real time
  - Concerns about video/audio lag, very dependent on connection
  - Make recordings separately, match up with other recordings
  - Technically simple way of collaborating on music
- Among Us Go
  - Like Among Us but the hunter eliminates other players by being in close proximity to them
  - Horribly impractical for real life
- Health game
  - The more steps you take, the stronger your character gets
  - PvP between characters when users encounter each other
  - Exercise in lieu of microtransactions

- Alien Isolation mobile
  - Find the Os, run away from Xs
  - When you view app, X’s catch up faster
  - Audio-only to avoid staring at phone all the time

Concerns:
- Hosting
  - Speed will be an issue
  - Might have to pay for this
- Engine
  - Unity?
  - We’re presuming that we can export the game to Android/iOS
- Hosting
  - There’s a data centre in Tokyo, but could be laggy elsewhere
- GPS
  - Might not be accurate and could be lag
  - Probably have to work with 5m cells

Game mechanics:
- Player goals:
  - Communicate*
    - Use “walkie-talkie” to communicate
    - Walkie-talkie creates noise
    - Use a beacon to indicate your position
  - Complete all objectives
    - Objectives are global, anyone can complete them
    - Game ends when objectives complete, survivors win
  - Avoid being caught by alien
    - Caught players are removed from the game
    - Game ends when all players eaten, everyone loses
    - If caught, location of players and alien are revealed; but you cannot interact with them
  - Hayaku
    - Players lose if clock runs out
- Alien is attracted by noise:
  - Movement (standing < walking < running)
  - Sight (if player is within x distance of alien)
  - Use of motion detector
  - Working on objectives
  - Walkie-talkie*
- Alien behaviour:
  - Number of aliens scale with number of players
  - Moves towards target based on proximity and noise
  - Won’t chase same character for more than x seconds*
    - This prevents one player from being perpetual decoy
  - Speed increases in proportion to noise caused by target
- Detecting alien:
  - Use motion detector
  - Sound (alien makes sound if closer than x distance)