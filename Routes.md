
```
Root:        http://server:8080/UniBox
```
All routes are defined beyond the static route of your tomcat instance. Basically we differ between **public** and **protected** routes. Public routes can be called by any client. Protected routes require a session and a user object which are only available if the client was authenticated with a valid cookie generated after confirmed credentials during the login process.

### Public Routes

#### Get Login Screen
```
Type:        GET|POST
URL:         /Login
Parameter:   error=[STRING]
ContentType: text/html
```
This Route is a straight forward to /login.html which is a static page serving the login formular. If anything went wrong due using the webservice you will be redirected to this screen and a error will be attached as a value for the error parameter.

### Protected Routes

#### Get dashboard
```
Type:        GET|POST
URL:         /Dashboard
Parameter:   -
ContentType: text/html
```
This Route is a straight forward to /dashboard.html which is a static page serving the frontend as a javascript webapp.

#### Get game and ranking lists
```
Type:        GET
URL:         /Database
Parameter:   request=[ranking|games]
Output:      application/json
```
This route is serving direct database selections for ranking and game tables/lists.

#### Create new player
```
Type:        POST
URL:         /Database
Parameter:   create=player&name=[STRING]&adminrights=[0|1]
Output:      text/html
```
This route can be used to create a new user. To grant admin privilegs to this user the adminrights parameter can be set to true (1) or false (0). The default password will be 'user'.

#### Create new category
```
Type:        POST
URL:         /Database
Parameter:   create=category&gametitle=[STRING]&numberofplayers=[INTEGER]
Output:      text/html
```
This route can be used to create a new game category. The name of this category can be choosen and the maximal count of players able to play together in one game instance has to be set.

#### Create new game
```
Type:        POST
URL:         /Database
Parameter:   create=game&gamename=[STRING]&catid=[INTEGER]
Output:      text/html
```
This route can be used to create a new game entry. The name of this game can be choosen and the game category e.g. catid has to be set to relate the game to a concrete game category.

#### Create new queue entry
```
Type:        POST
URL:         /Database
Parameter:   create=queue&gamename=[STRING]&catid=[INTEGER]
Output:      text/html
```
*NOT_IMPLEMENTED_ATM*

#### Create new game result
```
Type:        POST
URL:         /Database
Parameter:   create=result&gameid=[INTEGER]&playerid=[[INTEGER]&scoring=[INTEGER]
Output:      text/html
```
This route can be used to create a new result entry for a finished game. To get it done, you have to set the gameid, the corresponding playerid and the scoring, which yill be set in the database.

#### Join and leave game
```
Type:        GET|POST
URL:         /Game
Parameter:   action=[join|leave|whichgame]&gameid=[INTEGER]
Output:      text/html__
```
This route can be used by any client to join or leave a concrete game during runtime, identified by the related game id. If the game is already full or another error appearing you will receive a BAD_REQUEST Http-State and "error" as plain body response. If joining/leaving was successfull you get a "OK" Http-State and a "success" body response. To get to know if you are a participant of any game, you can request the game id of the joined game with 'action=whichgame' request.

#### Logout
```
Type:        GET|POST
URL:         /Logout
Parameter:   -
Output:      text/html
```
This route can be used by any client to invalidate the corresponing session. The callback will be a redirection to the public login formular.
