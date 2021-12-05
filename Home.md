Tournaments are special events that can occur during set periods of time, and offer different ways to race with items. 

# Settings
* **Frantic Items**(True/False): Checkpoints that give racers an item now give 3 and ignores positioning.
* **ForceItem**(list): Only items in a special list will be obtainable. 
* **Allowed Items**: Specifies which items are allowed to be earned in a given track. 
* **Anti-Gravity Mode**: Slow fall time!
* **Bombs Away!**: Tnt rains down around checkpoints. 
* **Start Time**: The day and time a tournament will start.
* **End Time**: The day and time a tournament will end.


# Plugin specifications

`[bool]` means it's optional but accepts parameters true, false, on, off. When not present, toggles current value.

/tournament has subcommands:
* `start <start time> <duration>`: Schedules a tournament. <start time> in format mm/dd-hh:mm. <duration> an integer, in minutes.
* `configure`: Sends chat messages with clickable text that set all available properties when clicked. Uses Conversations API?
* `frantic [bool]`: Changes whether frantic mode is enabled. Frantic gives 3x items and ignores placement.
* `items`: Uses clickable chat messages for adding/removing items allowed for use in the race.
* `forceitems [bool]`: Whether `items` option bypasses item place settings.
* `antigravity [bool]`: Changes whether horses have permanent slow falling.
* `bombs [bool]`: Changes whether bombs rain around checkpoints.
* `races`: Uses a clickable list to change what races this tournament applies to.
* `stop`: Un-schedules the current tournament.
