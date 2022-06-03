There are 3 values that can be configured: `MaxMinionCount`, `MinionPowerChance` and `MinionAttackTargetChance`.

All 3 values have a "base" and a "current" value. The base value is stored in a save file and persists between combats. The current value is not stored in a save file and is reset to the base value at the start of each combat. If you want to change the values and have them apply for the rest of the run, change the base value. If you only want to change them for the current combat, change the current value.

The base value is prefixed by `Base` and the current value has no prefix.

# Default values

`CustomCharSelectInfo` and `MinionConfigHelper` from Kobting/STSFriendlyMinions have been removed. To set a default for the configurable values for your custom character, set their base values in the constructor of your character:

```java
public class TheCustom extends AbstractPlayerWithMinions {
    public TheCustom(...) {
        super(...);

        setBaseMinionCount(5);
        setBaseMinionPowerChance(0.5);
        setBaseMinionAttackTargetChance(0.5);
    }
}
```

For base game characters, you probably should not change the default values, since this may conflict with other mods using the same library. However, if you do want to do so, patch their constructor to do the same thing as above:

```java
@SpirePatch(
        clz = AbstractPlayer.class,
        method = SpirePatch.CONSTRUCTOR
)
public class PlayerMinionConfigPatch {
    public static void Postfix(AbstractPlayer __instance) {
        MinionUtils.setBaseMinionCount(__instance, 5);
        MinionUtils.setBaseMinionPowerChance(__instance, 0.5);
        MinionUtils.setBaseMinionAttackTargetChance(__instance, 0.5);
    }
}
```

# `MaxMinionCount`

This value limits the number of minions a player can have. `addMinion` will do nothing and return false if this limit is exceeded. If you already have the maximum number of minions, and then you decrease the limit, the player can no longer add any new minions until they have fewer minions than the new limit.

This library does not provide a default "Too many minions" message pop-up, but you can easily implement that by setting `cantUseMessage` in `canUse` method of a card.

# `MinionPowerChance`

This value denotes the chance for an enemy monster to cast a Vulnerable, Frail, Weak, or Strength (Down) power to a random minion instead of the player. Setting this to anything between 0 and 1 will cause the monsters to use the `aiRng` to decide whether the power should be redirected and which minion to redirect it to. Setting this to 0 or 1 will skip the RNG call.

# `MinionAttackTargetChance`

This value denotes the chance for an enemy to change their attack intent from attacking the player to attacking minions. Any intent with an attack action included is eligible for this change. The minion to attack is randomly selected when the monster is deciding its next intent. If the minion dies before the monster attacks, the damage is redirected back to the player.

You can set unique `attackIntents` image textures in `AbstractFriendlyMonster` so that when enemies intend to attack this minion, unique intent images are shown to distinguish it from other minions. The description of the enemy's intent also shows the name of the minion being attacked.

Setting this to anything between 0 and 1 will cause the monsters to use the `aiRng` to decide whether the attack should be redirected and which minion to redirect it to. Setting this to 0 or 1 will skip the RNG call.