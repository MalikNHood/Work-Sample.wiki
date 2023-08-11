# Introduction to Dream XML file

There are many configurable fields within a finished "Dream" XML file. Below is an example of a "Dream" XML with every tag available for configuration.

_**IdrinthsDreamFrameworkExample.XML**_
```
<fiss><Header><Version>1.2</Version><ModName>Idrinth's Dream Framework</ModName></Header><Data><perk_id></perk_id><perk_file></perk_file><werewolf_only>0</werewolf_only><vampire_only>0</vampire_only><race_id></race_id><race_file></race_file><text>You open your eyes and see yourself sleeping in a bed. You can't move and lie there as if you were dead. Scared and weirded out by this out of body experience you awake.</text><effect_id>0xD69</effect_id><effect_magnitude>10</effect_magnitude><effect_duration>3600</effect_duration><effect_file>IdrinthDreamFramework.esp</effect_file><faction_id></faction_id><faction_file></faction_file><faction_rank></faction_rank><sex></sex><follower_id></follower_id><follower_file></follower_file><location_id></location_id><location_file></location_file><quest_id></quest_id><quest_file></quest_file><quest_stage></quest_stage><quest_stage_completed></quest_stage_completed><sound_id></sound_id><sound_file></sound_file><item_id></item_id><item_file></item_file><item_worn_only></item_worn_only><once_only></once_only><required_effect_id></required_effect_id><required_effect_file></required_effect_file><actor_value_name>Smithing</actor_value_name><actor_value_min>50</actor_value_min><is_violent></is_violent><is_horror><is_horror><is_sexual></is_sexual><is_in_interior></is_in_interior><is_in_exterior></is_in_exterior></Data></fiss>
```

Yes, it should look like that as a finished product. due to the nature of XML files, you cannot have any line breaks or spaces in between any chevrons (otherwise known as **>**, **<**). 

However, when working on it, this file will look like this;

_**IdrinthsDreamFrameworkExample.XML**_
```
<fiss>
 <Header>
  <Version>1.2</Version>
  <ModName>Idrinth's Dream Framework</ModName>
 </Header>
 <Data>
  <perk_id></perk_id>
  <perk_file></perk_file>
  <werewolf_only>0</werewolf_only>
  <vampire_only>0</vampire_only>
  <race_id></race_id>
  <race_file></race_file>
  <text>You open your eyes and see yourself sleeping in a bed. You can't move and lie there as if you were dead. Scared and weirded out by this out of body experience you awake.</text>
  <effect_id>0xD69</effect_id>
  <effect_magnitude>10</effect_magnitude>
  <effect_duration>3600</effect_duration>
  <effect_file>IdrinthDreamFramework.esp</effect_file>
  <faction_id></faction_id>
  <faction_file></faction_file>
  <faction_rank></faction_rank>
  <sex></sex>
  <follower_id></follower_id>
  <follower_file></follower_file>
  <location_id></location_id>
  <location_file></location_file>
  <quest_id></quest_id>
  <quest_file></quest_file>
  <quest_stage></quest_stage>
  <quest_stage_completed></quest_stage_completed>
  <sound_id></sound_id>
  <sound_file></sound_file>
  <item_id></item_id>
  <item_file></item_file>
  <item_worn_only></item_worn_only>
  <once_only></once_only>
  <required_effect_id></required_effect_id>
  <required_effect_file></required_effect_file>
  <actor_value_name>Smithing</actor_value_name>
  <actor_value_min>50</actor_value_min>
  <is_violent></is_violent>
  <is_horror><is_horror>
  <is_sexual></is_sexual>
  <is_in_interior></is_in_interior>
  <is_in_exterior></is_in_exterior>
 </Data>
</fiss>
```

This is a **much** more manageable and readable format, allowing you to see every modifiable function immediately.

In the next section, we will go over all 38 tags in detail and give an example for each.

# Dream XML Tags

### Perk_ID (optional)
**Description**: The local id of a required perk. This function necessitates whether a specific character perk must be obtained before a Dream is made available to the player.

**Function**: Decides whether a specific perk is a requirement for a Dream.

**Parameters**: A Perk ID must be used. Base Perk IDs are available [here](https://en.uesp.net/wiki/Skyrim:Skills) by navigating to the "Perks" table, and then finding the corresponding "ID" for the perk at hand.

**Example**: 
```
<perk_id>000f2ca6</perk_id>
```

### Perk_File

**Description**: The name of the file containing the perk

**Function**: 

**Parameters**: 

**Example**: 



### Werewolf_Only

**Description**: set to 1 if this is a dream for werewolves

**Function**: 

**Parameters**: 

**Example**: 



### Vampire_Only

**Description**: set to 1 if this is a dream for vampires

**Function**: 

**Parameters**: 

**Example**: 



### Race_ID (optional)

**Description**: The local id of the race this is for 

**Function**: 

**Parameters**: 

**Example**: 



### Race_File

**Description**: The name of the file the race is defined in

**Function**: 

**Parameters**: 

**Example**: 



### Text

**Description**: The text to display as dream

**Function**: 

**Parameters**: 

**Example**: 



### Effect_ID

**Description**: The local id of an effect to apply (optional), needs to be Fire&Forget targeting self

**Function**: 

**Parameters**: 

**Example**: 



### Effect_File

**Description**: The name of the file the effect is in

**Function**: 

**Parameters**: 

**Example**: 



### Effect_Duration

**Description**: The duration in seconds

**Function**: 

**Parameters**: 

**Example**: 



### Effect_Magnitude

**Description**: The effect's magnitude

**Function**: 

**Parameters**: 

**Example**: 



### Faction_ID (optional)

**Description**: The local id of the faction this is for

**Function**: 

**Parameters**: 

**Example**: 



### Faction_File

**Description**: The name of the file the faction is in

**Function**: 

**Parameters**: 

**Example**: 



### Faction_Rank

**Description**: _1=possible member, 0 and above is rank

**Function**: 

**Parameters**: 

**Example**: 



### Sex

**Description**: 

**Function**: 

**Parameters**: male, female or empty

**Example**: 



### Follower_ID (optional)

**Description**: The local id of the follower this is for

**Function**: 

**Parameters**: 

**Example**: 



### Follower_File

**Description**: The name of the file the follower is in

**Function**: 

**Parameters**: 

**Example**: 



### Location_ID (optional)

**Description**: The local id of the location this is for, do NOT use Tamriel under most circumstances

**Function**: 

**Parameters**: 

**Example**: 



### Location_File

**Description**: The name of the file the location is in

**Function**: 

**Parameters**: 

**Example**: 



### Quest_ID (optional)

**Description**: The local id of the quest this is for

**Function**: 

**Parameters**: 

**Example**: 



### Quest_File

**Description**: The name of the file the quest is in

**Function**: 

**Parameters**: 

**Example**: 



### Quest_Stage

**Description**: The integer_ID of the quest stage to check

**Function**: 

**Parameters**: 

**Example**: 



### Quest_Stage_Completed

**Description**: Set to 1 if the Quest_Stage has to be completed, set to 0 if it must not be completed

**Function**: 

**Parameters**: 

**Example**: 



### Sound_ID

**Description**: the local id of the sound to load

**Function**: 

**Parameters**: 

**Example**: 



### Sound_File

**Description**: the Filename of the modfile defining the sound

**Function**: 

**Parameters**: 

**Example**: 



### Item_ID

**Description**: the local id of any item that can be carried

**Function**: 

**Parameters**: 

**Example**: 



### Item_File

**Description**: the filename of the file defining the item

**Function**: 

**Parameters**: 

**Example**: 



### Item_Worn_Only

**Description**: Set to 1 to check if Armor is worn, doesn't work on other kinds of items

**Function**: 

**Parameters**: 

**Example**: 



### Once_Only

**Description**: Prevents this dream from being dreamed more than once if this is set to 1

**Function**: 

**Parameters**: 

**Example**: 



### Required_Effect_ID

**Description**: the local id of any item that can be carried

**Function**: 

**Parameters**: 

**Example**: 



### Required_Effect_File

**Description**: the filename of the file defining the item

**Function**: 

**Parameters**: 

**Example**: 



### Actor_Value_Name

**Description**: Name of the Actor Value, see [Wiki for a List](https://www.creationkit.com/index.php?title=Actor_Value_List)

**Function**: 

**Parameters**: 

**Example**: 



### Actor_Value_Min

**Description**: The minimum this value needs to be (excluding buffs, this is the base value)

**Function**: 

**Parameters**: 

**Example**: 



### Is_Violent

**Description**: Set to 1 if your dream is unusually violent

**Function**: 

**Parameters**: 

**Example**: 



### Is_Horror

**Description**: Set to 1 if your dream is unusually horrific

**Function**: 

**Parameters**: 

**Example**: 



### Is_Sexual

**Description**: Set to 1 if your dream is unusually sexual

**Function**: 

**Parameters**: 

**Example**: 



### Is_In_Interior

**Description**: Set to 1 if it should only be dreamed inside

**Function**: 

**Parameters**: 

**Example**: 



### Is_In_Exterior

**Description**: Set to 1 if it should only be dreamed outside 

**Function**: 

**Parameters**: 

**Example**: 


