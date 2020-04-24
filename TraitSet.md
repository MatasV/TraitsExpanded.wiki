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
* `TraitSet(CharacterObject character)`: The constructor for the TraitSet, if the passed in Character to the base constructor is null, the trait will initialize, but not activate. 
Inside of your own derived TraitSet constructor you'd want to add all of the newly created Traits inside of your trait List.
* `bool Activate()`: The function which activates the TraitSet and the Trait at the index 0 of the trait list.
* `bool Deactivate()`: The function which deactivates the Trait Set and the trait at the `CurrentTraitIndex`.
* `bool Upgrade()`: The function to Upgrade the current Trait to following one in the trait list.
* `bool Downgrade()`: The function to Upgrade the current Trait to previous one in the trait list.
* `MissionTick(MissionStatusInfo statusInfo)`: The Tick to keep track of everything Mission related. If your Trait Set keeps track of its requirements during a Mission, subscribe this function to the `public static MissionTickCall OnMissionTick` inside of the `TraitSystemBehavior`.
* `Campaigntick (CampaignStatusInfo statusInfo)`: The Tick to keep track of everything Campaign related. If your Trait Set keeps track of its requirements during a Campaign, subscribe this function to the `public static CampaignTickCall OnCampaignTick` inside of the `TraitSystemBehavior`.
* `GameTick(GameStatusInfo statusInfo)`: The Tick to keep track of everything Game related. If your Trait Set keeps track of its requirements during the whole Game session, subscribe this function to the `public static GameTickCall OnGameTick` inside of the `TraitSystemBehavior`.