# Front End Routes


#  '/' - homepage
#  '/user' - user profile
  - will display profile picture, favorite team, points accumulated, games attended, last game attended, number of badges earned 
## 'user/games' - list of all the games the user has attended
  - will display a scorebug for each game
## '/user/games/:id' page for each game the user attended
  - will display the location, a score bug, badges earned, any photos uploaded, and if applicable, a list of notable events
## '/user/stadiums' list of all of the stadiums the user has attended
  - will display a thumbnail of the stadium and the last date the user checked in
# '/photos' - display all all of the user's photos
# '/photos' [POST] - post a new photo
# '/badges' - display of all of the user's badges
## '/badges/:id' - page for each badge with image and accomplishment
#  '/teams' - list of all teams
##  '/teams/:id' - page for each team
# '/calendar' - calendar page
# '/games' - games
 - will display all of the games played in the next three days (each game will show stadium, city, and teams playing)
# '/stadiums' - list of all MLB stadiums
## '/stadiums/:id' - page for each stadium
  - will display the city, home team, and next three games played there (with time and visiting team)

