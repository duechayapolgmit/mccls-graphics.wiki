This page lists all of the general configurations that are available for users to edit to change how each feature works. Some configurations are also separated into different files, which are all listed here.

# General (`general.json`)
This file contains the majority of the configurations used throughout the web application. They are separated as follows:
* `info` - information about the event.
  * `event_name` - name of the tournament
  * `tagline` - an event's tagline
  * `date_time` - an event's date and time that it will take place - formatted as follows: `date month year hour minutes seconds timezone`
  * `game_amount` - how many games are played in the event. This is a threshold as to when the "FINAL DUEL" text is displayed.
  * `teams` - how many teams are in the event. This is used specifically for the "Current Standings" break screen as well as keeping track of the event as a whole, not just the top X amount of teams.
* `countdown` - information about the countdown feature of the web application.
  * `warning_starts` - if the warning option is enabled, indicates when the tick sounds would start playing when there's X amount of seconds left in the timer
  * `warning_tick_sound` - the tick sound that is played when there's X amount of seconds left in the timer (as indicated above)
* `overlay` - information about the overlay feature of the web application.
  * `toggle` - display toggles of each element on the overlay
    * `multiplier` - toggle display the text that is beside the game text and number
    * `game_logo` - toggle display the logos of the game
  * `header_text` - the text to be displayed alongside the game number
  * `placements` - the amount of placements to be shown
  * `score_limit` - the score boundary that would trigger the "yellow text" for scores, signifying that the team wins
* `event`- information about the event, specifically more focused on the inner-workings of the event.
  * `multipliers` - an array of multiplier text. The size of the array should be the same as the `game_amount` in `info`. If not, the multiplier beyond the size will display the default value of `x1.0`.
* `voting` - information about the voting screen of the web application.
  * `slots`- the number of game slots to be displayed
* `teams` - information about the teams overview screen of the web application.
  * `background` - sets the background of the teams overview screen. The background image must be accessible under the `/public` folder, e.g. if the image under the folder is "S4-BG.png" then the value of the field should be "/S4-BG.png" It is necessary to have a forward slash in front.
    - Otherwise, the background can be set to "none" to make the background transparent.
* `break_screens` - information about the break screens feature of the web application.
  * `minimum_wins` - minimum amount of wins for each player to be featured in the `wins_leaderboard` break screen.
  * `highlight_wins_amounts` - an integer array, containing the amount of wins to be highlighted with a different colour.
  * `rotation` - all configurations regarding the rotating of the break screens during the breakfiller/BRB screen
     - `rotate_time` - the amount of time (in seconds) of when the next screen would appear.
     - `random` - whether the selection of the next break screen is random (`true`) or sequential (`false`)
    - `in_rotation`- the array of break screen keys to be featured in the rotation.

# Break Screens (`break.json`)
This set of configurations are mainly used for the break screens feature of the application. This is different compared to the ones in the general file as it focuses on more details of the break screens themselves.
* `scales` - the scales of how the body content of each break screen type is displayed. Currently only two is configurable - `teams_overview` and `current_standings`
* `remarks` - bottom remarks for each type of break screen. Currently one is configurable - `team_analysis`
* `columns` - configure the columns for the card grid. This is an array of objects consists of the following:
  * `max` or `eq` - represents `>=` or `=` of the amount of cards in the card list.
  * `value` - represents how the rows are divided by with `n` being the amount of cards.
* `grid_list_scale` - configures the scales for each amount of cards in the card grid
  * `max` or `eq` - represents `>=` or `=` of the amount of cards in the card list.
  * `value` - represents the scale to be used.
* `wins_leaderboard_scale` - configures the scales for each amount of columns in the wins leaderboard
  * `max` or `eq` - represents `>=` or `=` of the amount of cards in the card list.
  * `value` - represents the scale to be used.
* `mvp_columns` - configures what text should be displayed for each header columns in the MVP leaderboards, for `public`, `event`, `weighted, `average` columns. Each column is configured as follows:
  * `title` - the first boldened line of the column
  * `substitle` - the second line of the column

# Colours (`colours.json`)
This represents the colours to be used in the web application in terms of hex-codes. This includes the following:
* `primary` - main colour scheme
* `secondary` - main colour scheme
* `highlight`
* `newcomer`
* `substitute`
* `gold`
* `silver`
* `bronze`
* `black`