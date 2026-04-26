This feature displays the a player's card, containing information of their name, avatar, wins count, and team colour.

To display this screen the user should use this URL - `localhost:3000/player/card/[name]`, where `[name]` is the name of the player.

Users can also screenshot the card by pressing the `s` key.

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
  - `card`: card component for the player's card 
* `team_members.json` - consisting of the information about the event's roster. The strucutre is as follows:
  - `teams`: key-value object, consisting of each team. Each team's key consists of an array of player's names. Example: `"RED": ["Duechayapol", "DueIsANerd", "DueFishes", "DueIsHere"]`.
    - Leaving the name blank (`""`) will produce a slot on the screen.
  - `new_players`: array of players who are new to the event. Displays the "newcomer" tagline on the card.
  - `sub_players`: array of players who subbed into the event.

# Query parameters
The colour of the card can be overriden by the following parameter:
* `?team` - changes the colour of the card, by specifying the team key, e.g. `?team=LIME`
  * All valid values are found in `data/team_info.json`. Invalid values will display the default grey background.