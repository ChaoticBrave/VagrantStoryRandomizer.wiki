The following page is a catalog of each previous version change for the randomizer.

## 0.9
* 0.9.2.0 (25/08/2026): Made stat randomization more flexible. Added the option for Ashley to use ultimate spells. Gave the option to randomize frame windows (stable).
* 0.9.1.0 (29/05/2026): Added an option to change Hellhounds in the City Walls to Ice Wolves. They will have blue textures, have their Fire and Water stats swapped, and can use an Ice Breath attack. Bugs with the progress bar and the Revert to Vanilla option have been fixed. The number of chains needed to learn Battle Abilities and their risk costs can now be randomized. Risk is actually balanced now when you pick Balance Ashley's Stats. Risk is now the damage cost stat by default, though you can choose to have it randomized (stable).
* 0.9.0.0 (23/04/2026): So huge that the changes will need their own list (stable):
	- Zenith QoL features.
	- Ashley build options.
	- Mandatory Iron Maiden option.
	- Open world option.
	- Break Arts randomization.
	- Music randomization.
	- Edited the Enemy Drops and Chest options so that players must fight Minotaur. Players will always be given Bronze, Iron and Silver keys in that order.
	- Fixed a bug where enemies can be randomized to have an additional texture layer. RIP Ice Wolf. You died an incomplete death...
	- Added a progress bar.
	- A cleanup is enforced after the the randomization is done. 
## 0.8
* 0.8.96.0 (11/11/2025): Added a library needed to get the randomizer working if said library hasn't been downloaded already. Ensured that the minimum HP and MP Ashley can have are 40 and 5 respectively even without the balanced option ticked (stable).
* 0.8.95.0 (23/10/2025): Updated the area progression option so that you have to go through Catacombs and Sanctum before the location is randomized. Fixed a bug where enemy models are not randomized in the Wine Cellar. Fixed several model randomizer crashes. Fixed a bug where a seed refusing to select Enemy Stats unticks Balance Enemy Stats (stable).
* 0.8.94.0 (14/10/2025): Updated the model randomizer so that bosses are not changed. Also edited some enemy models to be left intact to prevent freezes. Added the option to randomize the misc items in Ashley's bag, and a dropdown menu where you can choose the thresholds for how high or low Ashley's STR, INT and AGL can reach. The UI is also now in wide form (stable).
* 0.8.93.0 (27/07/2025): Changed the Chests randomizer so that the blades and grips produced have their original stats if Item Stats is not selected. For example, a produced Hand of Light will have 30 STR, 0 INT and -7 AGI. The randomizer will also scale to monitors that have apps and text at a size greater than 100%. When the game loads, the randomizer will now check the hash. If it matches a vanilla game, you won't have the opportunity to revert back until your copy is randomized. You will not be asked if you want to revert if you start randomizing a vanilla game (stable).
* 0.8.92.0 (31/05/2025): Fixed some bugs concerning Ghost appearances in the Catacombs and Orcs in Abandoned Mines B2. Also added an option to balance the item quantities from chests so they can only go as high as 10 (stable).
* 0.8.91.0 (28/03/2025): Altered the "Balance Item Stats" option so that the weapon and gem stats scale with game progression, and the item quantities do not go higher than 10. "Keep Item Stats" has had its name changed and effect inverted to be more consistent with how enemy parameters are named. Item stats will now be kept by default, and you need to tick "Item Stats" to see them randomized. "Item Stats" must also be ticked for "Balance Item Stats" to be available. If either "Balance Item Stats" or "Balance Ashley's Stats" are ticked, then agility drops will also be balanced by the blade and grip types you are using (stable).
* 0.8.9.0 (06/03/2025): Made the enemy stat randomizer stable, though you should still be careful using it. There is also the option to balance the enemy stats so they appropriate for the point in the game where they are encountered. Finally, the option to randomize Ashley's stats and equipment has been included (stable).
* 0.8.87.2 (10/11/2024): Created a initial version of an enemy stat randomizer. The randomizer will also accept seeds parameters properly, and no longer prompts you when reverting the game back to the vanilla maps and zones. The "Enemy Drops" parameter is also independent from the regular "Enemies" parameter (experimental).
* 0.8.87.1 (30/05/2024): Created a version of v0.8.87.0 which has the enemy model randomizer (experimental).
* 0.8.87.0 (28/05/2024): Saved seeds will now remember ticked parameters (stable).
* 0.8.86.0 (08/04/2024): Randomized weapon names, models and types are now consistent by default, with an option to make them inconsistent (stable).
* 0.8.85.0 (19/02/2024): A bug has been fixed where the "Keep Item Stats" parameter produces half-finished Gems in Weapons and Shields (stable).
* 0.8.84.0 (14/02/2024): A bug has been fixed where the chest in Rust in Piece wasn't being randomized and producing garbage data (stable).
* 0.8.83.0 (01/02/2024): Shields will now only refer to Shield models. No more cases of the Holy Win being a Shield! The Beast's Domain is now being counted as a boss room due to how there is a forced fight with Lizardmen. Being a boss room means the enemies won't be randomized. Shields no longer use negative values for Blunt, Edged and Piercing stats due to how they show up as positive in menus (stable).
* 0.8.82.0 (23/01/2024): Backwards travel for the area randomizer has been made more consistent. For example, if the next area after the Wine Cellar was Snowfly Forest, you can go back to the former through the latter. Though issues with the door code has meant that the Temple of Kiltia can no longer be a randomized destination. It will be missed... Blades will no longer use materials which can't be used with them, like Wood. This means less graphic glitches, hooray! Weapons will also now be randomized in a way where Grips will be set to those which can be combined with their paired Blade. This should make crafting a more consistent experience. You will also now be given the option to revert to the vanilla file system before you randomize. This will mean less buttons you have to press if you want a fresh randomized game (stable).
* 0.8.8.0 (21/11/2023): More stats are included in the "Keep Item Stats" option; chiefly the equipment material and weapon target sphere. An option has also been added where a randomized item will use that item's name and model. For example, a randomized Arbalest will use that name, item category, and the appropriate model. The "Revert to Vanilla" option should actually work properly now (stable).
* 0.8.7.0 (14/09/2023): Your BIN/CUE pair for the game no longer needs to be in the same folder as the randomizer, you can clear any stored seed, you can restore your game back to a vanilla state, and there are now tool tips explaining what each parameter does (stable).
* 0.8.65.0 (28/08/2023): Fixed a bug where custom seeds being added would have their final character erased when stored. When the chest randomizer produces a Grimoire, there will now only be one. Finally, when consumable items are randomized, the quantity can only go as high as 100 (stable).
* 0.8.6.0 (16/08/2023): Made several fixes to issues which I've left hanging for too long. Any items which were called "untitled" were starting to become nuisances, so they will no longer appear in chests nor as drops. Enemies will now only drop consumable items. Time Trial copies of bosses will no longer appear. Equipment types will only use names within their pools. For example, blades will only use names of blades. This should hopefully deal with problems when crafting where empty combinations are "eating" donors. There are now also options to balance randomized equipment stats and leave the stats intact. Finally, there should be no more cases where the randomizer outright skips operations. The main cost is that a console window will show up when executing each option you select. It won't be for very long though (stable).
* 0.8.5.0 (05/07/2023): Fixed several bugs. The first is one where Snowfly Forest can load up the Time Trial version of the Earth Dragon; which will lead to two versions appearing and potentially locking up the game. Secondly, more Town Center East areas will no longer lock up. Thirdly, models for equipment will now only be type-specific. For example, Shields can now only use Shield models. Finally, if Keys and Sigils will appear in chests, the quantity will now only be 1 (stable).
* 0.8.4.0 (24/06/2023): Fixed an issue where the randomizer would crash when given seeds of a greater value than 2,147,483,647. Objects needed to solve puzzles will also no longer be randomized (stable).
* 0.8.3.0 (13/06/2023): Fixed an issue where the Sanctum and Catacombs changed enemies which were initially Ghosts. If other enemies are fought in their places, the game will freeze. Ever since that issue was discovered, the randomizer was supposed to prevent from Ghosts from being changed. However, up until this release, a coding error prevented such an operation from working properly (stable).
* 0.8.2.0 (11/06/2023): Several bug fixes have been applied. Specifically for crashes in the Sanctum, Abandoned Mines B1, and Town Center. Options to save and enter seeds are now available (stable).
* 0.8.1.0 (18/05/2023): Fixed a dll dependency error (stable).
* 0.8.0.0 (10/05/2023): The entire randomizer has been converted to a GUI (stable).

## 0.7
* 0.7.2.0 (14/03/2023): To prevent further crashes, the enemies which weren't originally Ghosts won't be Ghosts. Rodent-Ridden Chamber is now exempt from enemy randomization (stable).
* 0.7.1.0 (13/03/2023): Ghosts in the Catacombs will not be randomized so as to prevent crashes (stable).
* 0.7.0.0 (28/01/2023): Grips can now be randomized in chests (stable).

## 0.6
* 0.6.0.0 (24/01/2023): A game progression randomizer has been added (stable).

## 0.5
* 0.5.1.0 (30/09/2022): Several bug fixes and QoL improvements have been added. There is less reliance on downloading Visual Studio, anything related to psinject has been delegated to another folder, agility penalties are less strict with weapons, Dummy enemies will not be included as enemies to be fought, and bosses aren't randomized anymore due to reports of softlocking.
* 0.5.0.1 (13/09/2022): An early room randomizer has been added (experimental).
* 0.5.0.0 (28/08/2022): The randomizer source code has now fully migrated to C++ (stable).

## 0.4
* 0.4.0.0 (28/05/2022): Chests are now fully randomized. Any chests which have story-important items will not have their consumable items randomized (stable).

## 0.3
* 0.3.0.6 (24/05/2022): Randomized the Gems which appear in treasure chests (experimental).
* 0.3.0.5 (22/05/2022): Randomized the Accessory which appears in treasure chests (experimental).
* 0.3.0.4 (18/05/2022): Randomized the Armor which appears in treasure chests (experimental).
* 0.3.0.3 (15/05/2022): Randomized the Shields which appear in treasure chests alongside their Gems. The item type for Blades will also now be randomized (experimental).
* 0.3.0.2 (29/04/2022): Randomized the Blades which appear in treasure chests. The Dark and Evil values of Weapon Gems will also now be randomized (experimental).
* 0.3.0.1 (23/04/2022): Randomized the Weapons which appear in treasure chests alongside their Gems (experimental).
* 0.3.0.0 (21/04/2022): Added random drop randomization (stable). psxinject from the psximager package is now used for mpd file replacement.

## 0.2
* 0.2.0.1 (12/04/2022): Altered rooms with treasure chests so that they actually randomize (experimental).
* 0.2.0.0 (12/04/2022): Altered rooms with treasure chests so that they actually randomize (stable).

## 0.1
* 0.1.0.1 (10/04/2022): Added random drop randomization (experimental).
* 0.1.0.0 (04/04/2022): Basic enemy randomizer using Python.