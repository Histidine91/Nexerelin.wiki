_(stub, to be fleshed out later maybe)_

Strategy AI tries to make factions take actions (in particular warfare, diplomacy, operative actions, and some construction) in a more 'goal-directed' manner.

Strategy-related details can be seen on the faction intels in the Strat. AI tab, or the intel of the specific action if applicable
old-ass dev screenshot: [strategyai.jpg](https://media.discordapp.net/attachments/1088848647585800322/1088849439029989376/strategyai.jpg?ex=65d8bc10&is=65c64710&hm=3be990390d5eeba4e6d21923404aa40839934207caac7509bceb138b5caba306&)

Mods can define their own concerns and actions in `data/config/exerelin/strategicAIconfig.json`.

## How it works
* Every so often the AI generates a bunch of 'strategic concerns', which are things like 'we can make a profit by producing more of this commodity' or 'this other faction holds a market that rightfully belongs to us' or 'our war weariness is high'.
* Each concern has a priority score, with the priority and the broader choice of concerns varying between factions based on their alignments and traits.
* The faction then picks the top 3 concerns by priority, and for each one generates a bunch of possible 'actions' to address the concern, and tries to do the action with the highest priority score.
* Typical actions are raids/invasions, diplomacy actions, operative actions, and industry construction.