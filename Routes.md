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
## '/user/stadiums' [POST] allows user to check in and add to list of visited stadiums
# '/photos' - display all all of the user's photos
# '/photos' [POST] - post a new photo
# '/photos/:id' [DELETE] - take down any posted photo user has posted
# '/badges' - display of all of the user's badges
## '/badges/:id' - page for each badge with image and accomplishment
#  '/teams' - list of all teams
##  '/teams/:id' - page for each team
# '/calendar' - calendar page
  - each day on the calendar will be shaded based on how many games are being played that day
## '/calendar/:id/games - list all of the games played on a chosen day
  - will display stadium, city, teams playing, and scores (if game is live) for each game played on a chosen day 
# '/games' - games
 - will display stadium, city, and teams playing, and scores(if game is live) for each of the games over the next 3 days
# '/stadiums' - list of all MLB stadiums
## '/stadiums/:id' - page for each stadium
  - will display the city, home team, and next three games played there (with time and visiting team)

