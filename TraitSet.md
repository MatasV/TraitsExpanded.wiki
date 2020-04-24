# TraitSet is an abstract class used to create new trait sets, all of these members can be overridden.
TraitSets are registered to the TraitSystemBehavior, via `RegisterTraitSet` method

***
# Properties
* `string Name`: The name of the trait set.
* `List<ITrait> Traits;`: The list of traits associated with this trait set.
* `string ID`: the ID of the tait set.
* `int CurrentTraitIndex`: The current index of the trait list.
* `NPCRestrictionEnum NPCRestriction`: The restriction used to single out an NPC type to be able to use this trait set.
* `bool IsActive`: The boolean to check whether the current trait set is active.
* `CharacterObject CurrentCharacter`: The character that this instance of the trait set is associated with.

***

# Methods
* Init(CharacterObject character): 