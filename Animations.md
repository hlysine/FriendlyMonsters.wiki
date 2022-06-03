This fork adds support for animations in minions. Adding animation to minions is similar to adding them to your character. Besides model animation, death and movement animations are also supported.

# Model animation

If you want the minion to be animated, pass in `null` for the image texture constructor parameter, and then load your own animations in the constructor.

Animation loading is done via `this.loadAnimation(AbstractAnimation)`. Spriter, G3DJ and Spine animations are all supported. If you are loading a Spine animation, don't forget to start the animation with `AnimationState.TrackEntry e = state.setAnimation(0, "YourAnimationName", true);`. See https://github.com/daviscook477/BaseMod/wiki/Custom-Character-Animations for detailed info.

Example:

```java
public static class ExampleMinion extends AbstractFriendlyMonster {
    public static final String NAME = "Example Minion";
    public static final String ID = "yourMod:example";
    public static final int MAX_HP = 50;
    public static final String ANIMATION = "resources/images/example_minion.scml";

    public ExampleMinion(float drawX, float drawY) {
        super(NAME, ID, MAX_HP, 
                0, 0, 200, 200, // hitbox x,y,w,h
                null, drawX, drawY);
        this.loadAnimation(new SpriterAnimation(ANIMATION));
    }
}
```

# Death Animation

Since minions are also `AbstractMonster`s, they have a default fade-out animation when they die. You can override that animation if you want, but that is not the death animation this library explicitly supports. 

The death animation here refers to the animation that plays on the minion when the player dies and enters the defeat screen. The minions stay and do nothing by default, which can look weird since the player is dead. If you want the minions to die together with the player, set `this.corpseImg` to an image texture. It will then be displayed on the death screen, like how the player's corpse is displayed. This works no matter whether the minion has animations loaded or not. Example:

```java
public static class ExampleMinion extends AbstractFriendlyMonster {
    public static final String NAME = "Example Minion";
    public static final String ID = "yourMod:example";
    public static final int MAX_HP = 50;
    public static final String ANIMATION = "resources/images/example_minion.scml";

    public ExampleMinion(float drawX, float drawY) {
        super(NAME, ID, MAX_HP, 
                0, 0, 200, 200, // hitbox x,y,w,h
                null, drawX, drawY);
        this.loadAnimation(new SpriterAnimation(ANIMATION));
        this.corpseImg = new Texture("resources/images/corpse.png");
    }
}
```

If you want a fancier animation, override `AbstractFriendlyMonster.playDeathAnimation` and add your own code there.

# Movement animation

You have to specify the location (`offsetX`, `offsetY`) of the minion when creating it, but you can modify its location later by setting `target_x` and `target_y`. This will cause the minion to move to the new location smoothly, similar to how `target_x` and `target_y` works in cards.
