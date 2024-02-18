_(stub, to be fleshed out later maybe)_

# Overview
Strategy AI tries to make factions take actions (in particular warfare, diplomacy, operative actions, and some construction) in a more 'goal-directed' manner.

Strategy-related details can be seen on the faction intels in the Strat. AI tab, or the intel of the specific action if applicable
old-ass dev screenshot: [strategyai.jpg](https://media.discordapp.net/attachments/1088848647585800322/1088849439029989376/strategyai.jpg?ex=65d8bc10&is=65c64710&hm=3be990390d5eeba4e6d21923404aa40839934207caac7509bceb138b5caba306&)

Mods can define their own concerns and actions in `data/config/exerelin/strategicAIconfig.json`.

## How it works
* Every so often the AI generates a bunch of 'strategic concerns', which are things like 'we can make a profit by producing more of this commodity' or 'this other faction holds a market that rightfully belongs to us' or 'our war weariness is high'.
* Each concern has a priority score, with the priority and the broader choice of concerns varying between factions based on their alignments and traits.
* The faction then picks the top 3 concerns by priority, and for each one generates a bunch of possible 'actions' to address the concern, and tries to do the action with the highest priority score.
* Typical actions are raids/invasions, diplomacy actions, operative actions, and industry construction.

# For modders
(work in progress)

## Writing a concern
First make a copy of `strategicAIconfig.json` in your mod.

Now in the original file we see an example of a concern:
```json
	"concerns":{
		"revanchism":{
			"name":"Revanchism",
			"desc":"We must take back our rightful territory of $market (size $size) from the vile $faction!",
			#"icon":"",	# if blank or unspecified, will default to faction icon (more generally, it uses whatever icon the code says to use)
			"classPath":"exerelin.campaign.ai.concern.RevanchismConcern",
			"tags":["military", "market", "canInvade", "canDeclareWar", "trait_irredentist"],
			"module":MILITARY	# which AI module handles this concern, mostly for organizational purposes
		},
```
The concerns table contains a list of concerns by their ID. Each concern is a table with name, description, icon, class path, tags and module.

### Tags
Some of the tags are quite important, as they control the concern's priority and what actions can be used for them. For instance, `military` tag gives a higher priority for factions with a high `militarist` alignment in their Nexerelin faction .json, while `trait_irredentist` increases priority for factions with that trait in the faction .json.

### Module
Each AI has `MILITARY`, `ECONOMIC` and `DIPLOMATIC` modules, primarily to help organize them in the intel GUI. A fourth `EXECUTIVE` module handles the actions afterwards.

## Concern's Java class
Your concern should extend `BaseStrategicConcern`. The following methods in the class are important to override: (TBD)