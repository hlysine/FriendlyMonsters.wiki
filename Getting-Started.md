Only minimal setup is required to add minions to your mod. Additional notes are also included for those migrating from Kobting/STSFriendlyMinions.

# 1. Create a minion

Minions extend `AbstractFriendlyMonster`, which provides additional functionality on top of `AbstractMonster`. The only thing you are required to implement in `AbstractFriendlyMonster` is the constructor, in which you specify the basic info of the minion:

```java
public static class ExampleMinion extends AbstractFriendlyMonster {
    public static final String NAME = "Example Minion";
    public static final String ID = "yourMod:example";
    public static final int MAX_HP = 50;
    public static final String IMG = "resources/images/example_minion.png";

    public ExampleMinion(float drawX, float drawY) {
        super(NAME, ID, MAX_HP, 
                0, 0, 200, 200, // hitbox x,y,w,h
                IMG, drawX, drawY);
    }
}
```

You can pass in null for the image texture if you are using animations. See [Animations](../Animations) for details.

You can control the minion in whatever way you want, but if you want the player to be able to choose the minion's move each round, you can add those options with the `addMove` method. A basic button with a tooltip is displayed for each option. You can add those options in the constructor of the minion, and then modify them later via the public methods on the minion. Example:

```java
public ExampleMinion(float drawX, float drawY) {
    super(NAME, ID, MAX_HP,
            0, 0, 200, 200, // hitbox x,y,w,h
            IMG, drawX, drawY);

    addMove(new MinionMove("Attack", this,
            new Texture("resources/images/move1.png"),
            "Deal 5 damage",
            () -> {
                AbstractMonster target = AbstractDungeon.getRandomMonster();
                DamageInfo info = new DamageInfo(this, 5, DamageInfo.DamageType.NORMAL);
                info.applyPowers(this, target); // <--- This lets powers effect minions attacks
                AbstractDungeon.actionManager.addToBottom(new DamageAction(target, info));
            }
    ));
    addMove(new MinionMove("Defend", this,
            new Texture("resources/images/move2.png"),
            "Gain 5 block",
            () -> {
                AbstractDungeon.actionManager.addToBottom(new GainBlockAction(this, this, 5));
            }
    ));
}
```

# 2. Extend `AbstractPlayerWithMinions`

`MinionUtils` contains all the methods required to manipulate minions. `AbstractPlayerWithMinions` provides shortcuts to those methods. Although it is not required, you should extend your custom character from `AbstractPlayerWithMinions` if you are using minions.

> If you have used Kobting/STSFriendlyMinions before, it requires you to extend `AbstractPlayerWithMinions` and return a `CustomCharSelectInfo` in the `getInfo`. `CustomCharSelectInfo` has now been removed and extending from `AbstractPlayerWithMinions` is no longer a requirement. If you wish to configure the default max minion count, simply add this in your player's constructor:
>
> ```java
> setBaseMinionCount(YOUR_NEW_MAX_MINION_COUNT);
> ```
> Other configurations can also be set in the same manner. See [Configurations](../Configurations).

# 3. Summon a minion

You may call `addMinion` or any other methods on an `AbstractPlayerWithMinions` directly, but this only works for your custom characters extending from that class:

```java
public void use(AbstractPlayer player, AbstractMonster monster) {
    if (player instanceof AbstractPlayerWithMinions) {
        AbstractPlayerWithMinions p = (AbstractPlayerWithMinions) player;
        p.addMinion(new ExampleMinion(200, 400));
    }
}
```

A better way is to use the equivalent methods in `MinionUtils`, which works for all characters, custom or not:

> The API of `MinionUtils` is similar to that of `BasePlayerMinionHelper` in Kobting/STSFriendlyMinions, but `MinionUtils` works for all types of players.

```java
public void use(AbstractPlayer player, AbstractMonster monster) {
    MinionUtils.addMinion(player, new ExampleMinion(200, 400));
}
```
