This feature displays the on-screen overlay of the event iself, configured by data from the JSON files, YAML configuration file, and GET requests from web browsers and Streamdeck. (due to limitations from Streamdeck software itself)

To display this overlay the user should use this URL - `localhost:3000/overlay`. To subscribe to data changes from the API, the user can use this URL - `localhost:3000/api/overlay/subscribe`.

<img src="https://github.com/duechayapolgmit/mccls-graphics/blob/main/wiki/mccls-graphics-overlay.png" height="500" width="auto"/>

> Example showcase of the event overlay being used on [MCC Live Show's MCC DD Live Commentary](https://www.youtube.com/watch?v=q2PAod9Mous) featuring [AnsiChan](https://twitch.tv/ansichan).

# JSON Data
There are three JSON files under `data` folder that contains the data necessary for the overlay.
* `game_logos.json` - contains data related to the game logos to be displayed when a game is selected to be shown, including the "key" of the game as well as it's logo. Considerations must be made to ensure that the logo fits within the square.
* `game_multipliers.json` - contains data related to the multiplier of each game (if applicable) corresponding to the game number.
* `team_info.json` - contains information about the team, player or entity. Two fields must be specified per each entry:
  * `name` - the full name of the entry, to be displayed on the overlay.
  * `icon` - the icon of the entry, to be displayed on the left side of the overlay.

# API Endpoints
The overlay can be changed via sending GET requests can be sent via the applications API endpoint (`localhost:3000/api/overlay`) with the attached queries affecting the event overlay:
* `?gameNo` - changes the game number, either `increase` to increase the count, `reset` to reset the count back to 1, or any number from 1-8.
  * Setting the number to 9 or above will make the "header" displays "FINAL DUEL" instead.
  * Setting the number between 1-8 will also trigger the process of selecting its respective point multiplier to be displayedd. Each game number and its respective point multiplier can be found in `data/game_multipliers.json`.
  * Invalid game numbers will display "x1.0" as the multiplier.
* `?game` - changes the game logo to be displayed. All game logos and their respective keys can be found in `data/game_logos.json`.
  * Invalid game key will display the default logo of MCC Live Show.
* `?place` - changes information about the team in the place specified, e.g. `place=1` for first place. Placements must be in the range between 1 and the number specified in the configuration file (`config/overlay.yaml`) This is to be used in conjunction with one of the following queries:
  * `&placeName` - changes the name and icon of the team in specified place. All team labels and their respective keys can be found in `data/team_info.json`. Invalid team key will display nothing.
  * `&placeScore` - changes the score of the team in specified place, either `increase` to increase the score by 1 or the points themselves. Default is `-1` to display the logo.
* `?dodgebolt` - changes the "play" icons to display points in the finale instead, if the value is `true`.
* `?status` - triggers the display of the status portion of the overlay (header and game logo) either `show` to show the status portion or `hide` to hide the status portion. Animations will be played if the request is sent when the overlay is still active.
* `?placements` - triggers the display of the placements portion of the overlay (top 2 teams) either `show` to show the placements portion  or `hide` to hide the placements portion. Animations will be played if the request is sent when the overlay is still active.
* `?reset` - when value is `true`, reset all the values of each component of the overlay to its default. The default values can be found in `state/defaults/overlay.json`

# Configurations
These configurations can be found in the YAML file (`config/general.yaml`) under `overlay`:
* `toggle` - display toggles of each element on the overlay
  * `multiplier` - toggle display the text that is beside the game text and number
  * `game_logo` - toggle display the logos of the game
* `header_text` - the text to be displayed alongside the game number
* `placements` - the amount of placements to be shown
* `score_limit` - the score boundary that would trigger the "yellow text" for scores, signifying that the team wins