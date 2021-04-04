_For changes before version 0.8, see [[Pre-0.8 Changelog]]_<br/>
_For changes before version 0.9, see [[Pre-0.9 Changelog]]_

## v0.10 "Demilitarized Zone" (unreleased) ##
* Updated for Starsector 0.95; various behaviors updated to match vanilla changes

### Gameplay ###
* Invasions have been disabled. Yes, you heard me
    * Can be turned back on with `enableInvasions` setting in exerelin_config.json, but any breakage of the game is on your head
        * Re-enabling invasion fleet requests requires editing rules.csv
        * Invasions will return in a future version
* Add "milestone" system (earn story points for doing specific things in the game)
    * Can be disabled in settings.json
* New insurance system
    * Purchased for specific ships in intel screen (no longer auto-paid by faction), premiums go up and down based on player's ship losses
    * Old insurance system can be re-enabled with setting `legacyInsurance` in exerelin_config.json
* Fleet adjustments for new spawning behavior
    * Invasion, raid, etc. fleets are about 20% smaller but have 25% more autoresolve strength for their size
    * Special task groups 40% smaller, but ships have two S-mods on average
* Agents can spend a story point to prevent failure, detection, or both
* Random sector: Janus Device granted at start
* Derelict Empire now uses own custom faction; should be stronger and have nicer UI
* Deciv colony event: Try not to pick a barter commodity the player doesn't have
* Pirate base bounties doubled compared to vanilla (even more at level 5)

### Bugfixes ###
* Fixed agent actions using the fail detection chance when action was successful, and success detection change when action failed
