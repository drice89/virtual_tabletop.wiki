Virtual Tabletop - an online tabletop game experience

## 1. New account creation, login, and guest/demo login (1 day, 5/10/20)
   * Users can sign up, sign in, log out - Steven Touba, Dillon Rice
   * Users can use a demo login to try the site - Dillon Rice
   * Users can't use certain features without logging in - Steven Touba
   * Redux implementation - Dias Iskrayev
## 2. Add board (grid and underlying images (1 day, 5/10/20)
  * User can add board image - Wayne Su
  * Game menu and background is functional - Wayne Su
  * User can increase or decrease the area of the grid to match the background image - Dias Iskrayev
  * User can lock the grid to image ratio - Wayne Su
## 3. Hosting on Heroku (.5 day, 10/11/20)
   * Production version of the site hosted on Heroku - Dillon Rice
## 4. User can add, change, remove game tokens or pieces to the board and move them around the grid. (1 day, 5/12/20)
  * game state is saved (posted) to the db after every change to the board
  * User can modify token properties like size
  * Token is draggable on the board and will snap to grid
  * Token is highlighted when it is moved
## 4. Multiple users can join the game and see it update in real time. (1 day, 5/13/20)
  * Multiple users can subscribe to the game at the same time
  * When a user changes the board state it is broadcast to everyone who is subscribed
  * Users can use a chat UI to send messages to the group. _Are we saving these messages to the game?_
## 6. Users can create game templates that are visible by other users (1 day 5/14/20)
  * User can create a game template that includes a pre-sized board and pieces/tokens
  * Team will seed game templates on this day
## 7. A production README (NB: check out the sample production README) (0.5 days, 5/15/20)
  * Production README available on GitHub
## 8. Allow users to roll virtual dice on screen (2 days, 5/16/20)
  * Deploy single use canvas over top of the board (with transparent background) that shows selected dice being rolled.
  * Includes a modal of box that allows for selection of number of dice and type of dice prior to roll
## 9. Sound effects (1 day, 5/16/20)
  * Allow users to set custom sound effects when interacting with the tokens  
  * Add jukebox that allow for a song or playlist to be broadcast to the channel
