The timer (`ChallengeTimer` in the code) counts time from when it is started by a player auntil it is stopped by the player or by challenge end behaviour.

## Format

The format used is "`days` **Days** `hours`**:**`minutes`**:**`seconds`". Days only show up if the time surpassed a day

Examples: 

`1 day 16:42:58`

`4:24:09`

## Command

`/timer`

Executing the command without any arguments opens the timer-ui.

Arguments:

- `resume` and `start`: Starts/resumes the timer
- `pause` and `stop`: Stops/pauses the timer
- `set`: Set the time (in seconds)
  * Subarguments: `<number>` (time in seconds)
- `load`: Loads the time saved in the config.yml
- `reset`: Resets the timer to 0
- `display`: Change if the timer should be displayed when it is running or paused (depends on the subarguments)
  * Subarguments: `[running|paused]`
- `color`: Change the timer's color when it is running or it is paused. Opens a ui when used without any subarguments
  * Subarguments: `[running|paused]`: When used without any subarguments, opens the respective color ui
    + Subarguments: `<color>` (A chatcolor or formatting color see ["Formatting codes"](https://minecraft.wiki/w/Formatting_codes) on the Minecraft wiki

## Permissions

### challenge.timer

Everything that has to do with the timer (even looking at the ui)

Default permission level: `op` (Every operator has the permission)