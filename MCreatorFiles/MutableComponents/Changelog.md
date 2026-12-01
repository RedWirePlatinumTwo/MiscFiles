# 6.0.0
- Added support for MCreator 2026.3 + NeoForge 26.3
- Fixed sign block text getting/setting filtering inconsistency with generators 1.20.1 and higher (tl;dr: misunderstood method parameter, unobfuscated code helped clear things up)
# 5.5.1
- Added /*@int*/ to all number input procedures just so MCreator knows how to handle it during code-gen
- Changed a procedure text "Color [x] to number (Built-in)" to "Color [x] to number (2025.2-)"
# 5.5.0
- The RGB to int procedure no longer supplies a manual alpha of 255 (even if I was the one to put it there in the first place)
- Changed the ARGB to int procedure text to "Convert Alpha: [a] R: [r] G: [g] B: [b]" just because it fits the order in which the numbers appear in the actual code
- Both RGB and ARGB to int procedures will clamp the color values from 0 to 255
- Number-clamping for certain procedure code for generators 1.20.4 and lower now use Mth.clamp instead of a manual Math.min + Math.max (functionally the same; just more readable)
- Added procedure: "Lerp color [x] to color [y] by scale [z]" in Utils (I took this idea from [Spidrone](https://mcreator.net/user/737845/spidrone) sorrynotsorry)
- Updated procedure code of "Get font ID of [component]" for 26.1.2 to prevent potential crashes
# 5.4.0
- Added updateJSONURL + pluginPageID to plugin.json
- Improved helper method code "getPageOrEmpty" for minecraft versions 1.20.4 or lower
- Slightly improved procedure code for: Get color of [component]
- Added procedure: [component] with custom click event of id [id] NBT data [nbt] (min 26.1.2) -- NBT Tags plugin required to send NBT data
- Added global trigger: On custom click event (min 26.1.2)
# 5.3.0
- Added procedure "Get color of text format style [style]" in Utils
- Added procedure "Remove format style [style] from [component]" in Actions
- Slightly improved generated code for "Get insertion of [component]" and "Get shadow color of [component]"
# 5.2.0
- Slightly improved helper method code of "withClickEvent" for 1.21.8+ (again)
- Added procedure "[Component] with insertion [text]"
- Added procedure "Does [component] have insertion"
- Added procedure "Get insertion of [component]"
# 5.1.0
- Improved helper method code of "withClickEvent" for 1.21.8+
- Added procedure "Get page from ChangePage click event of [component] (min 1.21.8)", allowing you to directly get the page value as a number instead of a stringified version of it
# 5.0.3
- Improved "Get copy of item from hover event of [component]" for 26.1.2
# 5.0.2
- Improved the (helper method) code for "Get component from book [item] at page index [#]" + removed artificial 100-size cap for 1.20.6+
- Improved code for the following procedures: "Get total number of pages for book [item]" and "For each page in [item] as [component iterator] do [x]" 
- The title string will be capped to 32 characters for 1.20.6+ when applying book contents to item
# 5.0.1
- Fixed "Get [x] from entity from hover event of [component]" procedures for 1.21.8+
- Improved code of "Get name of entity from hover event of [component]" for generators 1.20.4+
# 5.0.0
-  Added support for MCreator 2026.2 + NeoForge 26.1.2
- Added procedure "[component] with custom font [font id]" (To make fonts, a link has been added to this page for a tutorial)
- Added procedure "Get font ID of [component]"
# 4.0.11
- Improved code generation for procedures that need a template or an anonymous object method
- Setting text color of a component for any generators 1.21.1 or lower will no longer error if the number input isn't an integer (I never used opt.toInt on those apparently????)
# 4.0.10
- The datalist for the "Component with text format style" has been converted to a dropdown list. Existing procedures will not be impacted by this change (I just wanted to remove an unnecessary element from the plugin)
# 4.0.9
- Added head/tail compatibility support for all generators lower than 1.21.8
# 4.0.8
- Minor change to the js file of this plugin so it doesn't conflict with another plugin (that I am still working on)
# 4.0.7
- Added missing text.properties line for the "Return mutablecomponent" procedure block
# 4.0.6
- Changed BlocklyVariableType of variable from mutablecomponent to MutableComponent. This does, however, mean you will have to re-create local variables in any procedure that uses it. Global variables, however, are unchanged.
# 4.0.5
- Slightly changed the forge-generator check on component player variables to make it more accurate
# 4.0.4
- Global component player variables should no longer error if on an MCreator version 2023.4-2024.4 on a Forge generator
- Encoding a component to Json will now safely return a JsonPrimitive if something goes wrong
# 4.0.3
- Dropped support for Forge 1.19.2 and made the minimum MCreator supported version 2023.4 due to plugin compatibility issues
- Component appending now accepts strings alongside components
- Cleaned up nbt component storage code for global world variables for 1.21.8
# 4.0.2
- Removed now-redundant MutableComponent casts for 1.20.4+ Component globals code (Yet another minor cleanup)
# 4.0.1
- Global components for versions 1.20.4+ will now only copy the result if read is successful (Just a minor code cleanup)
# 4.0.0
The BIG one™️
- ALL global variable scopes are now supported!! Woohoo, yippee!!!!!!!!!!!! (If any errors arise, write something in either the issue tracker or comment on this page; and please, PLEASE be specific with what the issue is. Other than that, have fun :D )
# 3.7.1
- Added the "is_custom_loop" extension for the book-page-foreach procedure because I overlooked it (now it allows break/continue)
# 3.7.0
- Added procedure "Is translation arg for [component] at index [number] a [type]" in Data
- Added procedure "Get translation arg for [component] at index [number as [type]" in Data
- Added procedure "Get number of translation arguments for [component]" in Data
- Added procedure "Does [item] have book contents" in Data
- Added procedure "For each page in [item] as [component iterator] do [foreach]" in Actions
- Added a checkbox for the "Get display name of [item] as component" to optionally remove surrounding brackets
# 3.6.1
- "Get translation argument as [Number]" will now properly get a double (Turns out casting double to Number isn't very safe, woops)
# 3.6.0
- Moved procedure "Get total number of pages for book [item]" to the data category
- Added procedure "For each translatable argument stored in [component] do [statement]"
- Added procedure "Is translation argument a [type]" in Utils
- Added procedure "Get translation argument as [type]" in Utils (Changes colors!!! wowie!!!)
# 3.5.0
The Translatable Component Update™
- Added procedure "Is [component] translatable"
- Added procedure "Get translation key of [component]"
- Added procedure "Does translatable [component] have fallback (min 1.19.4)"
- Added procedure "Get fallback of [component] if translatable (min 1.19.4)"
- Added procedure "Get death message from [damagesource] with [entity] as victim (min 1.19.4)"
- Added procedure "Is key [txt] valid for current language (Note: "current language" literally just means whatever language the game itself is on)
- Moved "Add components as pages to book:" and "Apply book contents to [item] with title: [txt] author: [txt] generation: [num]" to Actions, just because keeping them in Utils while the main book content creator is in Actions felt weird
- Added procedure "Component from translatable key [txt] ([checkbox] with fallback: [txt]) with translation args:". The accepted inputs for translations args include text, booleans, numbers, and components. NOTE: 1.19.2 has no fallback string, so the input + checkbox will be ignored entirely.
# v3.4.2
- Added parentheses to the procedures for getting the display name of an item/entity to prevent potential build errors
- The procedure "Convert JSON [jsontxt] to Component" will now safely return an empty component if parsing fails
# v3.4.1
- Re-named the blockly mutator file to prevent clashes with Just Enough Recipes
# 3.4.0
- Updated the procedure "Get component from book [item] at page index [int]" to be safer & return an empty component if it fails
- Added procedure "Get total number of pages for book [item]" in Utils
- All generators will be able to use helper methods if your MCreator version allows @addTemplate usage (otherwise, fallback to anonymous Object method)
# 3.3.0
big update (wowie)
- Added procedure "Create book contents and do [statement]" in Actions
- Added procedure "Add component as pages to book:" in Utils
- Added procedure "Apply book contents to [itemstack] with title: [string] author: [string] generation: [number]" in Utils. Additional note: the number is automatically clamped from 0 to 3. The above procedures added also means that the CHANGE_PAGE Click Event finally has a use yippee!!!!!!!!!! 
- Added procedure "Get component from book [itemstack] at page index [number]". Note: the number is auto-clamped from 0 to 99 to minimize crashes.
- Added procedure "Convert [component] to JSON" (You could store components as global variable strings with this perhaps, at least until I (maybe) add support for directly saving Components as global variables other than GLOBAL_SESSION)
- Added procedure "Convert [JSON string] to Component"
- The number input in the get/set sign text procedures are no longer silently subtracted by 1 in the generated code. Additionally, the procedures will now read "line index" instead of just "line" just for clarification. This does also mean you will have to update any existing procedures if either the get/set blocks are used (tee-hee sorry)
- Added procedure "[component] with ChangePage ClickEvent with page index [number] (min 1.21.8)". This is primarily because the ClickEvent class has changed between 1.21.4 and 1.21.8, and the ChangePage inner-class uses an integer instead of a string.
# 3.2.1
- Added another alternate procedure which is basically the newer Component-append mutator but as a data block (I know, I know, I've been adding some *real* unique stuff with these 2 updates /s)
# 3.2.0
- Added an alternate procedure for appending MutableComponents to another but using a blockly mutator, reducing the need to copy-paste the old procedure multiple times. (I also don't really know how to "convert" the old non-mutator procedure to the new one, so I just made it separate. Also thank u NerdyPuzzle for helping)
# 3.1.6
- Added support for 2026.1 for my ploogin
# 3.1.5
- MutableComponent color-setting for Forge 1.20.1 and lower will use an anonymous object method to avoid using `${input$component}` twice, as `MutableComponent.withColor` does not exist in those earlier versions
# 3.1.4
- Edited several procedures to add customBlockIndex, reducing the chances of a variable collision error
- "Get sent chat/Set sent chat" procedures both include a warning at the bottom of the procedure UI to mention that it only works for the "Player sent chat" trigger (as opposed to having the event name being part of the procedure text)
# 3.1.3
- I've decided that version constraint syntax is stupid, actually, so procedures with a version limit will now read (min x.xx.x)
# 3.1.2
- Shaved one(1) line of code from the "send successful command message" procedure for versions 1.20.1> by removing redundant final boolean line
- Revised some of the procedure texts to make the greater/lesser-than signs point *properly* in terms of versions it supports
# 3.1.1
- Slight changes to executing command from entity/world position for 1.21.4+ to prevent any unintentional _resultComp overwrites
# 3.1.0
- Added procedure "[component] with shadow color [number]"
- Added procedure "Does [component] have shadow color"
- Added procedure "Get shadow color of [component]" (returns black by default if nonexistent)
- Note: All 3 procedures listed above work in versions 1.21.4 and above
# 3.0.2
- Shifted the "Empty component" block in "Append [component1] to [ccomponent2]" over to component1
- Moved "Component with text [txt]", "Component from translatable key [txt]", and "Text from component [comp]" over to Utils
# 3.0.1
- Changed all procedures that used a variable getter as a mutablecomponent placeholder to instead use "Empty Component"
# 3.0.0
- Added support for 2025.3 / NeoForge 1.21.8
# 2.3.2
- Slightly changed data code for procedures on Minecraft versions 1.20.4 or lower to prevent variable-collision build errors
- Fixed "Get entity name from hover event of [component]" being broken for Minecraft versions 1.20.4 or lower post-v2.3.1
# 2.3.1
- Improved data code on certain procedures on Minecraft versions 1.20.4 or lower to avoid generated code clutter with ${input$component} being used twice
# 2.3.0
- Revised all procedure colors to allow visual changes if the Blockly editor saturation/brightness values are edited instead of a fixed RGB value
- Added procedure "Component from translatable key [text]"
# 2.2.2
- "Convert R:[a] G:[b] B:[c] to number" procedure will now provide a default Alpha value of 255
- Slightly changed text for 2 procedures
# 2.2.1
- Fixed "Color [x] to RGB (Built-in)" not working because I mis-named the java.ftl file
# 2.2.0
- Fixed getting R, G, and B values from an RGB color causing build errors if using a variable as the RGB value
- Improved the code look of converting RGB to number
- Added procedure "Convert R:[a] G:[b] B:[c] Alpha:[d] to number" to Utils
- Added procedure "Get Alpha from RGB [x]" to Utils
- Added procedure "Color [x] to RGB (Built-in)"
- Added procedure "Color [x] to RGB (2025.3+)" (Note: 2025.3 is currently not supported and I don't want to add support for unstable snapshot versions. For versions 2025.3 or lower, the option to pick a color will not appear as its something specifically added to 2025.3+)
# 2.1.0
- Added support for Forge 1.19.2
# 2.0.0
- Added support for NeoForge 1.20.6
- Added support for NeoForge 1.20.4
- Added support for Forge 1.19.4
- The "(NF Only)" text for the few procedures that have it will now show the minimum generator version that the procedure supports.
# 1.2.2
- Added proper labeling for mutablecomponent-related stuff
# 1.2.1
- Added 2025002 in the list of supported versions
# 1.2.0
- Added Forge 1.20.1 support (Setting custom item name isn't possible for Forge, but at least setting display name is)
# 1.1.3
- Un-did util stuff for NeoForge 1.21.1 procedures for the sake of 2024.4 support
# 1.1.2
- Fixed a few procedures with number inputs giving errors
# 1.1.1
- Replaced "Get (reference of) entity from hover event of [component]" with "Is entity from hover event of [component] type of [entitytype]" (Entity reference would return null if it was a player)
# 1.1.0
- Moved "Empty Component" to Utils
- Changed text slightly for a few procedures
- Added "SHOW_ENTITY" to the dropdown list of the component hover event type check procedure
- Added procedure "[component] with hover event with entity [entity]"
- Added procedure "Get (reference of) entity from hover event of [component]"
- Added procedure "Get UUID from entity from hover event of [component]"
- Added procedure "Get name of entity from hover event of [component] as component"
# 1.0.1
- Setting click and hover events to components will no longer error when using local variables
