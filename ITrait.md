## ITrait Interface is used to create new traits to be registered inside of a TraitSystem.

***

# **Properties**
* `string Name`: The name of the trait that will show up inside of the game.
* `string Desc`: The description of the trait that will show up inside of the game.
* `int Cost`: The cost of acquiring this trait.
* `string IconPath`: The folder path to the Icon file that will be associated with this Trait.
* `bool isActive`: A boolean to keep track of whether the current Trait's effect is currently applied to a character.
* `CharacterObject`: The reference to the character that this trait belongs to.

***

# **Methods**
* `void Init()`: The method which invokes when the Trait is initialized (created).
* `bool Activate(CharacterObject character)`: The method which is called when the trait is Activated. (called from the TraitSet)
* `bool Deactivate(CharacterObject character)`: The method which is called when the trait is Deactivated. (called from the TraitSet)
