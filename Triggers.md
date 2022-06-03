Triggers are functions in minions and minion powers that are called when certain game events happen. Some of the player's triggers are forwarded to minions so that their powers work correctly. Here is a list of all the triggers currently forwarded to minions:

- `AbstractFriendlyMonster.takeTurn`
- `AbstractFriendlyMonster.applyEndOfTurnTriggers`
- `AbstractPower.atEndOfRound`
- `AbstractFriendlyMonster.applyTurnPowers`
- `AbstractFriendlyMonster.applyStartOfTurnPostDrawPowers`
- `AbstractFriendlyMonster.applyStartOfTurnPowers`
- `AbstractFriendlyMonster.updatePowers`
- `AbstractPower.onVictory`
- `AbstractFriendlyMonster.applyPowers`
- `AbstractPower.onAfterUseCard`
- `AbstractPower.onUseCard`
- `AbstractFriendlyMonster.playDeathAnimation`