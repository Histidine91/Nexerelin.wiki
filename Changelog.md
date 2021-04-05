_For changes before version 0.8, see [[Pre-0.8 Changelog]]_<br/>
_For changes before version 0.9, see [[Pre-0.9 Changelog]]_

## v0.10 <release name pending> (unreleased) ##
* Updated for Starsector 0.95; various behaviors updated to match vanilla changes
   * Note: No warranty for or protection against breakage (minor of major) of Galatian Academy quests caused by invasions is provided. Use at your own risk. As always, it is recommended to have played at least one game of Starsector without Nexerelin.

### Gameplay ###
* Add a "story victory" for completing the Galatian Academy quest chain up to its existing extent
* Add "milestone" system (earn story points for doing specific things in the game)
    * Can be disabled in settings.json
* New insurance system
    * Purchased for specific ships in intel screen (no longer auto-paid by faction), premiums go up and down based on player's ship losses
    * Old insurance system can be re-enabled with setting `legacyInsurance` in exerelin_config.json
* Fleet adjustments for new spawning behavior
    * Invasion, raid, etc. fleets are about 30% smaller but have 43% more autoresolve strength for their size
    * Special task groups 40% smaller, but ships have two S-mods on average
* Agents can spend a story point to prevent failure, detection, or both
* Random sector: Janus Device granted at start
* Derelict Empire now uses own custom faction; should be stronger and have nicer UI
* Deciv colony event: Try not to pick a barter commodity the player doesn't have
* Pirate base bounties doubled compared to vanilla (even more at level 5)

### Bugfixes ###
* Fixed agent actions using the fail detection chance when action was successful, and success detection change when action failed
