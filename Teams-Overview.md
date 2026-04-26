This feature displays the teams overview screen, consisting of all teams and players in an event. This by data from the JSON files.

To display this screen the user should use this URL - `localhost:3000/teams`.

Users can also screenshot the screen by pressing the `s` key.

<img src="https://github.com/duechayapolgmit/mccls-graphics/blob/main/wiki/mccls-graphics-teams.png" height="500" width="auto"/>

> Example showcase of the teams overview screen for MCC: Hermit Takeover

# JSON Data
There are three files under `data` folder that contains the data necessary for the teams overview page.
* `player_info.json` - consisting of information about the player. The structure is as follows:
    - `name`: display name on the teams overview screen
    - `full_name` (optional): display name on the player's card (another feature)
    - `wins`: amount of wins the player has
    - `profile`: the profile picture of the player. If the player has no profile field, the default "crown" picture will be used.
    - `avatar`: the player avatar
* `team_info.json` - consisting of the information about the team. The structure is as follows:
  - `name`: name of the team
  - `colour`: background colour of the team's picture slot
  - `icon`: icon of the team
  - `card`: card component for the player's card (another feature)
* `team_members.json` - consisting of the information about the event's roster. The strucutre is as follows:
  - `teams`: key-value object, consisting of each team. Each team's key consists of an array of player's names. Example: `"RED": ["Duechayapol", "DueIsANerd", "DueFishes", "DueIsHere"]`.
    - Leaving the name blank (`""`) will produce a slot on the screen.
  - `new_players`: array of players who are new to the event. Displays the yellow background in the name.
  - `sub_players`: array of players who subbed into the event. Displays the lime background in the name.

# Configurations
These configurations can be found in the config file (`config/general.json`) under `teams`:
* `background`- sets the background of the teams overview screen. The background image must be accessible under the `/public` folder, e.g. if the image under the folder is "S4-BG.png" then the value of the field should be "/S4-BG.png" It is necessary to have a forward slash in front.
    - Otherwise, the background can be set to "none" to make the background transparent.