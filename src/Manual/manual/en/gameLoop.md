# Game Loop

Runeburner is played by animating [golems](golem), those [golems](golem) have a set of runes that dictates their abilities and an [incantation](incantations) that dictates their actions. [Golems](golem) move on a 2d grid and perform various actions on the [world](world).

The game runs on a fixed-rate tick. Each tick the game will run every [incantation](incantations) once to get the action that that [golem](golem) should perform. Then it will filter out actions that are impossible to perform. Finally it will add progress to every action as actions are not instantaneous.

The objective in each realm is to script your golems so their actions satisfy that realm's goals (shown in the world view). When all goals are satisfied, the realm is complete and you can claim its rewards.
