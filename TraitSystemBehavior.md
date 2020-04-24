### The behavior, registered inside of the MB `CampaignBehaviors` is responsible for keeping track of all available TraitSets, heroes and their Traitsets, registering new ones, and calling Ticks for the registered TraitSets to keep track of progress to next upgrade.

***
# Events
* `CampaignTickCall OnCampaignTick`: currently called every second and transmits `CampaignStatusInfo` to all subscribers.
* `MissionTickCall OnMissionTick`: currently called every second and transmits `MissionStatusInfo` to all subscribers.
* `GameTickCall OnGameTick`: currently called every second and transmits `GameStatusInfo` to all subscribers.

***

# Methods
* `void RegisterTraitSet(TraitSet set, List<CharacterObject> charactersToGiveTraitTo = null)`: The methods that is used to register new TraitSets into the game and to (optionally) provide certain characters with them from the get go.
