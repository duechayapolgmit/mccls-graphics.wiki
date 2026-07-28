This feature displays the on-screen voting overlay containing games that are up for voting in the event, configured by data from the JSON files, JSON configuration file, and GET requests from web browsers and Streamdeck. (due to limitations from Streamdeck software itself)

To display this screen the user should use this URL - `localhost:3000/voting`. To subscribe to data changes from the API, the user can use this URL - `localhost:3000/api/voting/subscribe`.

<img src="https://github.com/duechayapolgmit/mccls-graphics/blob/main/wiki/mccls-graphics-voting.png" height="500" width="auto"/>

> Example showcase of the voting screen being used on [MCC Live Show's MCC SB Live Commentary](https://www.youtube.com/live/Rgj7IqGWhyg) featuring [Seapeekay](https://twitch.tv/Seapeekay). The graphics used are at the left-hand side of the screen.

# JSON Data
There is one file under `data` folder that contains the data necessary for the voting screen.
* `game_logos.json` - contains data related to the game logos to be displayed when a game is selected to be shown, including the "key" of the game as well as it's logo. Considerations must be made to ensure that the logo fits within the square.

# API Endpoints
The voting screen can be changed via sending GET requests can be sent via the applications API endpoint (`localhost:3000/api/voting`) with the attached queries affecting the event overlay:
* `?game` - adds a game to the voting screen. All game logos and their respective keys can be found in `data/game_logos.json`.
  * `slot` - when added to the former parameter, the slot will be set to the game provided
* `?slotChosen` - choose a slot that contains the game, displaying a lime background for the game chosen. This will trigger the following sequence:
  * After the game is chosen, a timer of 30 seconds is activated.
  * Once the timer is up, the slot will be reset, clearing the game and resetting the background to black. The game in the Event Overlay would also be changed the game that was in the slot.
* `?display` - triggers the display of the voting screen either `show` to show or `hide` to hide. Animations will be played if the request is sent when the voting screen is still active.
* `?reset` - when value is `true`, reset all the values of each component of the voting screen to its defaults. The default values can be found in `state/defaults/voting.json`

# Configurations
Configurations for this feature can be found in the JSON file (`config/general.json`) under `voting`. All details are indicated in the [General Configurations](https://github.com/duechayapolgmit/mccls-graphics/wiki/General_Configurations) page.
