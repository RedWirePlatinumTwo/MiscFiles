# 8.1.0
- Added procedure  "Is active effect [mobeffectcategory]" in Utils
- Added procedure "Is [blockstate] an air block" in Data
- Fixed "Is Entity Teleport event caused by [reason]" erroring for 1.21.4 or higher if "ChorusFruit" is selected
- Fixed certain pre-set DataComponent default-setting errors that allowed strings as ResourceLocations/Identifiers for 26.1.2+ because i forgot to replace ResourceLocation with Identifier
- Re-added global trigger names to all blocks under the "Global Trigger Procedures" category thanks to Chromium MCreator (aka any 2026 release) allowing lengthier procedure texts/lack of truncation
- Added (semi-redundant) global trigger "Furnace fuel burn time (max 26.1.2)". Unlike MCreators Item Extension element, this gives you a little more flexibility to group items and give it the same burn time (or set a global burn time for everything. your choice, really)
- Added procedure "Set fuel time of item to [number]" for the global trigger added above 
- DataComponent COOKING_FUEL for 26.3 allows a number input value for the "Set default component [component] of [item] to [value]" procedure, with the exception that the value does not halve in Smokers/Blast Furnaces 
# 8.0.1
- Included NeoForge 26.3 new registry fields + datacomponents for plugin datalists
# 8.0.0
- Added support for MCreator 2026.3 + NeoForge 26.3
# 7.2.2
- Added chinese translations for recent procedure additions
# 7.2.1
- Fixed crash regarding removing multiple active effects from an entity whilst iterating through them
# 7.2.0
- Added procedure "For each active effect of [entity] as ID: [string id] do [foreach]" in the Actions tab
- Added the following active effect getters in the Utils tab: Duration, Amplifier, (is) Ambient, (is) Visible (aka are particles visible)
- Added procedure "Remove active effect" in Utils
- Removed unnecessary restrictions for placeholder procedure blocks that prevented it from being meaningfully right-clicked to duplicate or copy on Chromium MCreator versions (which, unfortunately, doesn't retroactively apply to existing procedures)
# 7.1.2
- Added `/*@int*/` and `/*@float*/` to certain number data procedures (Mainly so MCreator knows how to handle it during certain operations)
- Procedure "Clamp [x] between min: [y] and max: [z]" now uses `Mth.clamp` for generators 1.20.4 and lower
- Updated procedure "Can [entity1] find [entity2]" so the input for entity2 is only used once
# 7.1.1
- Added proper chinese translations for recent procedure additions
# 7.1.0
- Added procedure "Set XP amount to [x] for global trigger"
- Added procedure "Set XP level amount to [x] for global trigger"
- Further slightly optimized code for the text-split-foreach procedure (the _splitContent will only show up as a variable if delimiter is included in the array)
# 7.0.5
- Optimized generated code for the text-split-foreach procedure
# 7.0.4
- Improved generated code for the text-split-foreach procedure so ${statement$foreach} is only used once
# 7.0.3
- Improved code for the PlaceholderEvent class for both Forge + NeoForge (this also changes how the global trigger gets the dependencies)
- Slightly improved code of "Get spawn egg from [entity] or AIR if no item exists" for versions 1.21.8 and lower
# 7.0.2
- Added updateJSONURL and pluginPageID to plugin.json
# 7.0.1
- Added new keys for DataComponents and Registries for NeoForge 26.1.2
# 7.0.0
- Added support for MCreator 2026.2 + NeoForge 26.1.2
# 6.5.11
- Improved code generation for procedures that need a template or anonymous object method. This also essentially replaces the old timed loop anonymous object method in favor for the more modern class, even if *that* is wrapped in an object. Procedure-wise, nothing changes. Code-wise, things are more consistent across versions (which also prevents stuff like v6.5.9 from occurring in the future)
# 6.5.10
- The datalists for registries and data components have been updated to include all possible usable entries for that version (Fun fact: Data components had 67 entries across all versions, but 1.20.6, the minimal version that supports data components, only has 56 (valid) entries. So... no more potential compile errors with that)
# 6.5.9
- Fixed "Get Z position of block between two entities" returning X for generators 1.21.1 and lower
# 6.5.8
- Added (unofficial) language support for simplified chinese
# 6.5.7
- Moved "Get entity from string uuid [string] from provided world" back to the Data category (I never moved it back after migrating UUID procedures to its own plugin)
# 6.5.6
- Removed support for Forge 1.19.2 and changed minimal supported MCreator version to 2023.4 because I just actually checked if my plugin truly does support 2022.3, and turns out it never did
# 6.5.5
- The default text for the "Get object from registry" procedure now reads "minecraft:sharpness OR sharpness" to show that a namespace isn't required (it's always been that way, this update simply aims to make it clearer)
# 6.5.4
- Trimmed the text on the procedure for dealing damage to entity with custom death key + damage source because text too long and me no likey
- Added "Get level of applied enchantment" as a placeholder input for the applied-enchantment-foreach procedure (Existing procedures will have a blank placeholder input, but no issues will arise from it)
- Moved the "literal" checkbox in the text-split-foreach procedure to a more fitting location
# 6.5.3
- Minor improvements to the string-split-foreach procedure (string inputs are now only evaluated once)
- Added procedure "Set level of applied enchantment to [num]" to Utils (for use inside the "For each enchantment applied to [item] as [stringiterator] do" procedure)
# 6.5.2
- I forgot to include a closing parenthesis in the regex pattern for including the split content in the string-split-foreach procedure, resulting in runtime crashes (woops)
# 6.5.1
- All plugin versions will now be able to use helper methods in the generated code if your MCreator versions allows for it. Basically: If you're on 2025.1 or higher, but on a generator of 1.20.1 Forge, your generated code will use helper methods (instead of ugli cringe anonymous Object methods, blegh)
- Improved the code of a few helper methods to shave off unneeded lines
- The string-split procedure now includes a checkbox to include the split content itself in the array. By default, this is off.
- The procedure to deal damage with custom dmg source + localized text is no longer supported on 1.19.2
# 6.5.0
Sowwy 4 lack of updates, heres some actual content to make up for it:
- Added procedure "Get tick delay of timed loop" in Utils
- Added procedure "Is mob [entity] persistent"
- Added procedure "Make mob [entity] persistent"
- Added procedure "Can mob [entity] pick up loot"
- Added procedure "Set CanPickUpLoot of [entity] to [boolean]"
- Added procedure "Get lifetime of world in ticks"
- Shortened the RedwiresTimedLoop class for NeoForge 1.21.4 or higher upon realizing that I didn't need setTicks or getIterator as I could just access the fields directly
- The procedure code for "Does [itemstack] have [datacomponent]" now uses ItemStack.has(DataComponent) instead of using (ItemStack.get(DataComponent) != null) (just a style preference)
# 6.4.1
~~Sorry for lack of updates lately. you see: retail drains the absolute life out of me. anyways.~~ edit: no longer applies (I mean yeah job-having isn't the greatest but it's no longer draining at least)
- Added support for MCreator 2026.1 
# 6.4.0
- Added procedure "Clamp number [x] between min: [y] and max: [z]" in Utils
- Slightly changed procedure text of "Get object from registry" procedure + added a "warning" comment with variables that can be used inside the statement
- Added a warning line for both "Get (display name/version string) of mod from id" procedures to clarify that it only checks active mods
- Re-colored the "Modify/Remove default component of [item]" procedures to fit in with the other global trigger procedures + changed texts
- Improved code for getting spawn egg item from entity type (Forge 1.20.1 and lower uses `ForgeSpawnEggItem.fromEntityType`)
- Reverted code change for getting block that enderman is holding *just* to avoid the ever-so-slight overhead with creating Optional instances
# 6.3.7
- Improved all global trigger procedures to include a warning line at the bottom of the procedure UI (so I'm not limited to the procedure blocks UI size)
- Try-only, try-and-catch, and directly set itemstack variable procedures have some unique warnings of their own
# 6.3.6
- Slightly improved several procedures with the main goal being reducing generated line output + adding customBlockIndex to more procedures (likely more than I should have, but eh)
- Improved "Get object from registry" procedure to only require a registry field. forgeregs.yaml is now basically reverted to how it was before I merged regclasses.yaml into it
- "Set sound event" procedure now uses a safer holder wrapper: `BuiltInRegistries.SOUND_EVENT.wrapAsHolder` instead of `Holder.direct` to prevent any crashes
- The "set damage to [x]" procedure for global damage triggers now better separates what event should be picked based on Forge/NeoForge (mind the gap inbetween NeoForge and the event name, I intentionally added a miniscule server-side icon just to "bypass" the 3-dot text cutoff)
# 6.3.5
- Yknow what? Screw version constraint syntax. Procedures limited by versions will instead read (min x.xx.x) or (max x.xx.x)
# 6.3.4
- Version constraint syntax is confusing (Flipped greater/lesser than signs to appropriately tell what version certain procedures/events support)
# 6.3.3
- Slight code change to sending a successful command message for versions 1.20.1< (turns out I didn't need a final boolean)
- Added customBlockIndex to the code of the try-and-catch util procedure to prevent variable collisions
- Added a checkbox for both try-and-catch and try-only procedures to catch Throwable instead of Exception (which should only be enabled if you know what you're doing)
# 6.3.2
- Attempting to set a global variable with "Directly set *LOCAL* itemstack [var dropdown] to [item]" will now error on purpose because I'm EVIL!!!!!!!!! (the real reason being to prevent confusion regarding unintentionally writing to a *local* variable of the same name and type)
# 6.3.1
- Moved "Remove all instances of .copy() from [statement]" to the Utils category
- Changed the text in "Directly set itemstack" procedure to specify that it only works with *local* variables. For global variables, use the regular variable-set block + the new statement procedure.
# 6.3.0
- Minor improvements to RedwiresTimedLoop util class
- Added procedure "Get spawn egg from [entity] or AIR if no item exists
- Added procedure "Remove all instances of ".copy()" from [statement]"
# 6.2.3
- Revamped functionality of the timed loop procedure for 1.21.4+. For versions older than that, the variable names have been changed to prevent possible compile errors.
# 6.2.2
- Added (value = Dist.CLIENT) to the @EventBusSubscriber of "Client tick update" to prevent dedicated server crashes (teehee woopsies)
# 6.2.1
- The world dependency for "Client tick update" global trigger now uses Minecraft.level instead of Minecraft.player.level()
- Added some automatic null-checks if a procedure using the "Client tick update" global trigger requires the "world" dependency or "x, y, z" (which null-checks Minecraft.player)
# 6.2.0
- Set all util methods for 1.21.4< procedures to "private static" (not that it really matters procedure-wise anyway)
- Added global trigger "Client tick update". This is *not* the same as "doing something on player tick but client-only", as this event can fire each tick even if target entity or world is null. (With that being said, null-checks are highly recommended to avoid crashing). Personally, I added this for my C2S packets.
# 6.1.2
- Added a method override for "isCancelable" for the Forge version of PlaceholderEvent to actually allow event "canceling"
# 6.1.1
- Added client-side indicator to "Is [entity] moving" procedure (curse you deltamovement \*shakes fist at air*)
- Added client-side indicator to "Are overlays hidden" (This one probably should have been more obvious, but still)
# 6.1.0
- Added client-side indicator to the "Is keybind pressed" procedure (This does still work on both sides on singleplayer sessions, but will only be true on the client for multiplayer sessions)
- Added @Nullable annotations for each of the PlaceholderEvent fields (just in case)
- "Is provided world singleplayer" is now works on both sides instead of server-only
- Added procedure "Local player" in Utils
# 6.0.7
- Fixed Builder.sourceEntity(Entity) in PlaceholderEvent not properly setting sourceEntity (woops)
- Changed extras to allow it to be part of Builder
# 6.0.6
- Changed most PlaceholderEvent private final fields to public final (and removed the getter methods)
- Added a public extras Map field to pass any optional arguments not listed
# 6.0.5
- Removed x, y, and z fields from PlaceholderEvent in replacement for Vec3 pos
- Added damagesource, direction, and dimension dependencies to the Placeholder event
# 6.0.4
- Moved all UUID-related procedures (except for get entity from string UUID) over to my new plugin
- Added data procedure "Remove ".copy()" from itemstack code [itemstack]"
- Slightly changed text of "Directly set itemstack [var] to [itemstack]" to clarify that it removes ".copy()" from its code
- Added "event" Placeholder Event. This does not exist in normal means, and is only really there if you wish to use the blockly UI in procedures whilst executing said procedure somewhere else (or modify the cancel behavior) in custom code.
# 6.0.3
- Small but appreciable error change for the 1.21.8 tagGetUUID error-throwing if tag is null
# 6.0.2
- Removed the OnlyIn(Dist.CLIENT) thing for ALL versions of "On anvil updated" global event. Was entirely un-needed (I forgot it was even there tbh) and allows you to skip the game warnings about OnlyIn for said procedures that use the event (on 1.21.8).
- "Player block speed tick" and "Player harvest check tick" have both been renamed to better fit with the other tick-update events (this includes text *and* files as well). You will now see the tick info text at the bottom of your screen like the others, but you will have to manually re-select the event from the dropdown list.
# 6.0.1
- Added null-checks to the 1.21.8 get/has NBT UUID util files to prevent crashes on world load
# 6.0.0
- Added support for 2025.3 / NeoForge 1.21.8
- Added event "Item crafted from anvil (1.21.8<), mainly serving as a replacement for "Item output taken from anvil" as both events function differently.
- Changed markings for procedures/events that are only supported on specific minecraft versions with  < and > (ex: 1.20.4< means 1.20.4 or greater, 1.21.4> means 1.21.4 or lower)
# 5.5.4
- Getting the entity that a player is spectating will no longer (manually) return null if it's spectating itself/isn't spectating anything
- Added customBlockIndex stuff for certain data procedures to prevent potential build errors (thanks Klemen for removing backwards compatibility btw. very helpful)
# 5.5.3
- Fixed a thing where I accidentally screwed up "Get entity from string uuid" in versions 1.20.6 or lower
# 5.5.2
- Changed code of "Get entity from literal uuid [uuid]" to be a simple one-liner instead of creating a method (or anonymous object, depending on the Minecraft version)
- Moved all UUID-related procedures (except for UUID comparison) to a new plugin tab labeled "UUID"
- Removed the "regclasses.yaml" datalist
- Improved the "forgeregs" datalist to include the data from regclasses.yaml
- The "Get object from registry" procedure no longer uses a second field for defining class type
# 5.5.1
- Added server-side indicator for getting entity from string/literal UUID and executing command from entity/world with permission level (Note: getting entity from numeric ID works both sides, so that is intentionally left without an indicator)
# 5.5.0
- Added get, has and set UUID data tag procedures for both items and blocks
# 5.4.2
- Re-named the file of "Get literal UUID of [entity]" procedure so it doesn't clash with MCreators string uuid getter
- Added some extra strings in text.properties for UUID-related var stuff, although currently useless
- Moved "Is literal UUID [uuid] same as [uuid2] to the MCreator logic tab
# 5.4.1
- Added procedure "Is literal UUID [uuid] same as [uuid2]" (I forgot to include this before 😔)
- Changed text of the UUID-NBT-get procedure to line up with the other NBT procedures
# 5.4.0
- Slightly changed text for "Is UUID [txt] valid" and "Get entity from UUID [txt] from provided world" to clarify that it uses *string* UUIDs.
- Added procedure "Get literal UUID of [entity]"
- Added procedure "Does [entity] have custom UUID NBT tag [tagname]"
- Added procedure "Get UUID from [entity] custom NBT tag [tagname]"
- Added procedure "Set [entity] custom UUID NBT tag [tagname] to [uuid]"
- Added procedure "Get entity from literal UUID [uuid] from provided world". Main reason I did all this is because I learned that parsing a string UUID every tick can tank performance in comparison to directly using UUID
# 5.3.0
- Revised all procedure colors to allow visual changes if the Blockly editor saturation/brightness values are edited instead of a fixed RGB value
# 5.2.0
- Slightly changed text for the "Create clone of [entity]" procedure just to clarify that it also spawns said entity
- Removed "Client-side only" indicator from "On anvil updated" event (No idea why I thought it was client-side only but it fires on both sides)
- Removed "Server-side only" indicator from "Item output taken from anvil" event for the same reason as above
- Added procedure "End procedure" in Utils. Literally just `return;`, stopping any code below this block from running. **DO NOT USE IN PROCEDURES USED TO RETURN VALUES. IT WILL CAUSE BUILD ERRORS**. Some loop procedures will error with this, so I recommend breaking out of the loop and *then* using this.
- Added procedure "Set new target for source entity to [entity] (Entity sets attack target)". Noticed that if you set the attack target of source entity directly from the event, it can cause a stack overflow, so this procedure helps avoid that. ("No entity" also works as an entity input)
# 5.1.4
- Added a null-check for the static cloned entity procedure
# v5.1.3
- Changed text of procedure "Get default name of [entity]" to "Get name type of [entity]"
- Added UUID randomizing to prevent cloned entities from despawning on world reload
- Added procedure "Static cloned entity of [entity] (no spawning)", functioning similarly to "Static entity instance of type [x] (no spawning), except it'll create a static entity with the same data as the entity input
# 5.1.2
- Slightly changed the text_split_foreach procedure code to use the default value operator instead of re-assigning a (potential) missing value
- Added a procedure "Attempt to do [x] print error to console [y]", which is a copy of an already-existing procedure, just without the statement if it fails
- Slightly changed the text.properties line for try_and_catch
# 5.1.1
- "Is provided world hardcore" is no longer a server-side only check
# 5.1.0
- Added support for Forge 1.19.2 for anyone that still uses that
# 5.0.0
I said I wouldn't be supporting lower versions... but I've decided that's a lie.
- (Re)Added support for NF 1.20.6
- Added support for NF 1.20.4
- Added support for Forge 1.19.4 (To the one who asked me to make a backport of either 1.19.2 or 1.19.4 a year ago, your wish finally came true)
- The "(NF Only)" text for the few procedures that have it will now show the minimum generator version that the procedure supports.
# 4.5.0
- Changed entity-from-UUID procedure text to "Get entity from UUID [string] from provided world" just to clarify that it only searches in that given world/dimension
- Added 2025002 to the list of supported versions in plugin.json so 2025002 will be supported whenever the full release comes out
- Added procedure "Get numerical ID of [entity]" (requested by mooth (bnuuy) from the NeoToolKit server)
- Added procedure "Get entity from numeric id [number] from provided world" (also requested by mooth (bnuuy) from the NeoToolKit server)
# 4.4.0
- Added procedure "For each enchantment applied to [item] as ID [string iterator] do [statement]"
- Added procedure "Enchantment level iterator" in Utils utils for the applied enchantment loop
- Added procedure "Attempt to do [statement1] if failure, do [statement2] [printerrorcheck] print error to console" in Utils
- The procedure for getting an object from its (neo)forge registry is now 2 lines shorter in code
# 4.3.2
- DataComponent ITEM_MODEL takes an item as a value instead of a string for setting default components
# 4.3.1
- Procedures "Remove default component [datacomp] of [item]" and "Set default component [datacomp] of [item] to [value]" no longer use the "provided itemstack" procedure output, instead using the item picker procedure.
- "Set default component [datacomp] of [item] to [value]" now allows the following to be edited more simply: DAMAGE, MAX_DAMAGE, MAX_STACK_SIZE, REPAIR_COST, ITEM_NAME, CUSTOM_NAME, USE_COOLDOWN, NOTE_BLOCK_SOUND, ITEM_MODEL, TOOLTIP_STYLE. (I currently do not have enough time to explain what value types these datacomponents allow specifically, but I will explain it later)
# 4.3.0
- "Break out of/Continue with next iteration of timed loop" procedure no longer accepts procedures under it
- Added procedure "Does [itemstack] have [datacomponent] (NF Only)"
- Added event "Modify default components of item (NF Only)"
- Added procedure "Set default component [datacomponent] of [item] to [value] (NF Only)"
- Added procedure "Remove default component [datacomponent] of [item] (NF Only)"
# 4.2.0
- Support for Forge 1.20.1 has been re-added (5 procedures, however, simply cannot work with Forge; those have been listed to have "(NF Only)")
# v4.1.1
- For anyone that uses the "string split foreach" procedure pre-4.1.0, this change will prevent all procedures that use this from causing errors
# v4.1.0
- Added a "literal" checkbox for the "string split foreach" procedure that chooses whether the "tosplit" string should be taken literally or as regex
- Added procedure "Get default instance of [item]"
- Added procedure "Repeat [string] [amount] times"
# v4.0.3
- Un-did util stuff for 1.21.1 because addTemplate doesn't work for Mcreator 2024.4 :((((
# v4.0.2
- "Text split foreach" now takes the [tosplit] string as a literal instead of regex
- Slightly improved code for "Get object from registry [builtinregistry] class type: [class] registry id: [stringid]"
# 4.0.1
- "Is UUID [string] valid" procedure has been separated into a method (I forgot to do it before)
# 4.0.0
- Forge is kil
- Added support for NeoForge 1.21.4
- Combining certain procedures together should no longer give you "illegal attempt to redefine an existing match binding"
- Renamed category "Event-specific Actions" to "Global Trigger Procedures"
- Changed category file names so procedures from this plugin won't potentially merge with another plugin
- Added category "Utils"
- Added "Get default name of [entity]"
- Added "Is keybind [key] being pressed"
- Added "Is provided world singleplayer"
- Added "Is provided world hardcore"
- Added "Is default game mode of provided world [gamemode]"
- Added "Get tick rate of the provided world"
- Added "Send command failure message [msg]"
- Added "Send command result message [msg] inform admins [boolean]"
- Added "Do [statement] for each world in server-side"
- Added "Set default game mode of provided world to [gamemode]"
- Added "Set difficulty in provided world to [difficulty] ignore difficulty lock [boolean]"
- Added "Set tick rate of provided world to [amount]"
- The "Is entity teleport event caused by" check is now a field dropdown instead of a datalist
- Added event "Entity finished converting"
- Added procedure "Set repair cost of [item] to [amount]"
- Added procedure "Set custom item name of [item] to [txt]"
- Just like MCreator, (most) of the procedures now create methods for procedure code instead of creating Objects with anonymous methods
# 3.5.0
- Removed "Chunk loaded into world" event (see [Chunk Manager](https://mcreator.net/plugin/109717/chunk-manager-20) for that event + other useful chunk procedures)
- Added procedure "Set food properties onto [item] with nutrition: [n1] saturation: [n1] can always eat: [checkbox1] eat fast: [checkbox2]"
- Added procedure "Set max damage of [item] to [maxdmg]"
- Added procedure "Set max stack size of [item] to [stacksize]"
- Added procedure "Is UUID [string] valid"
# 3.4.0
- Added global trigger "Entity being converted"
- Added procedure "Is [entity] flying"
- Added procedure "Get the fall distance of [entity]"
- Added procedure "Are Overlays hidden"
- Added procedure "Directly set itemstack [variable] to [itemstack]"
# 3.3.1
- The x y z values for "Entity teleports" no longer uses the *target* x y z values and instead uses the position before teleportation. additionally, prevX prevY prevZ have been removed in exchange for targetX targetY targetZ
# 3.3.0
- Removed "Enderman teleports" in favor for "Entity teleports"
- Added procedure to check what caused the teleportation event (TP command, spreadplayers command, ender pearl, ender entity, or chorus fruit)
# 3.2.3
- Added support for Mcreator 2024.4 (Didn't need to make any code changes woohoo!!!!!!!!!)
# 3.2.2
- Revised the text in "Set damage to [amount]" procedure to specify what global triggers should be used in forge/neoforge for it to work
# 3.2.1
- "Set damage to [amount]" procedure will need to be used under "Entity is attacked" trigger for NeoForge, but will still remain as "Before entity is hurt" for Forge. The text has been changed in parentheses for this procedure.
# 3.2.0
- Removed "Get block inbetween [entity] and [sourceentity] (Will make procedures unusable if used)
- Added "Get X position of block inbetween [entity] and [sourceentity]"
- Added "Get Y position of block inbetween [entity] and [sourceentity]"
- Added "Get Z position of block inbetween [entity] and [sourceentity]"
# 3.1.0
- Changed variable names for "repeat [x] times with [y] tick wait" procedure block to more appropriately fit the procedure.
- Added Global trigger: Chunk loaded into world
- Added procedure block: Get block inbetween [entity] and [sourceentity] (If "can [entity] find [sourceentity]" returns false)
- Removed global trigger "Player starts using item" (Use "Player uses item" instead)
- The "Player harvest block tick" block pos variables now use the block pos arguments provided in NeoForge.
# 3.0.0
- Added support for NeoForge 1.21.1
- Removed support for NeoForge 1.20.6
- Fixed "Get (display) name of [blockstate]" procedure not working with NeoForge because I somehow managed to make it blank.
- Added "Set carried block of enderman [entity] to [blockstate]".
- Added "Get block that enderman [entity] is carrying".
- Added "Remove block enderman [entity] is carrying".
- The "Get object from registry" procedure block now requires the world dependency.
- "Timed loop iterator" no longer has a checkbox to start from 0 or not, making it so it always starts at 0.
- Revised the texts in 2 procedure blocks to make it look a little better.
# 2.1.0
- Fixed "Player block speed tick" event giving an error with NeoForge
- Added "Is [entity] spectating [sourceentity]"
- Added "Get entity [entity] is spectating"
# 2.0.0
- Removed support for NeoForge 1.20.4
- Added support for NeoForge 1.20.6
- Fixed "change sound event to [x]" giving an error for NeoForge
- Changed the category of "Is sound played same as [x]" to Event-specific Actions
# 1.3.1
- Fixed build error that sometimes appears when using "continue with next iteration of timed loop"
# 1.3.0
- Improved timed loop breaking
- Changed "break out of timed loop" procedure block to either break out or continue with the next iteration of the timed loop
- Changed the current and total variables in the timed loop procedure block from double to int
- Fixed minor bug when using the timed loop iterator block with the "create text with" block
# 1.2.7
- Added a check for the "Player block speed tick" event to prevent game crashing if the position values are null
- Added the null indicator image for the "Create a clone of entity" and "Get entity from UUID" procedures
- Added a checkbox to choose whether or not the whole string should be used if the string array is empty for the text split procedure block (true by default)
# 1.2.6
- Fixed "(break out/continue with next iteration) of loop" procedure block giving errors with the text split procedure block
# 1.2.5
- Changed x,y,z dependencies for anvil events to player position for 2 reasons: 
  1. that the block position may not always be anvil
  2. there is no real way I can actually get the anvil blockpos other than getting the block you're looking at
# 1.2.4
- Fixed x,y,z errors for both sound played events (copying straight from the "enderman teleported" code was a bad idea)
- Added x,y,z dependencies for both anvil events (Anvil block position)
# 1.2.3
- Fixed actions tab collapsing (FOR REAL THIS TIME I SWEAR)
# 1.2.2
- Fixed x,y,z values for "Player harvest check tick" giving errors when on NeoForge 1.20.4
# 1.2.1
- Slightly changed the "timed loop iterator" and "repeat wait with tick wait time" procedure blocks to (hopefully) further prevent actions tab collapsing
# 1.2.0
- Fixed Actions tab collapsing in 2023.4
- Fixed both sound played events not being usable in NeoForge 1.20.4
- Added "volume" and "pitch" dependencies for both sound played events
- Added a "Player starts using item" global trigger
- Re-added support for the older 2024.1 version if you don't want the bugfix version.. for some reason
# 1.1.2
- "(Break out/continue with next iteration) of loop" can now be used with the text split and get-all-entities procedure blocks
# 1.1.1
- Changed 2024.1 supported version to the latest version
# 1.1.0
- Added "string iterator" to the text split procedure block
- Added "timed loop iterator" for the timed loop procedure block
- Added "Create a clone of [entity]"
- Added "Set ticks in timed loop to [number]"
- Added "For each entity in the current world as entityiterator do [foreach]"
