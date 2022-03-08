# Index
* [GUI Design Document](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document)
   * [General Idea](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document#general-idea)
   * [UI Concept](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document#ui-concept)
      * [Main Menu](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document#main-menu)
      * [HUD](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document#hud)
      * [Pause](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document#pause)
   * [Similar UI](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/GUI-Design-Document#similar-ui)

[<< Return Home](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki)

# General idea
The objective of the UI in this game is make a clear and intuitive HUD to make easy for player to follow the important areas of the game.

# UI Concept
## Main Menu
There are only four options in the main menu, but "play" and "settings" will have another menu inside to be mor organaiced and accesible. 

![Menu Screen](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/main_menu_design.png)
 
![Menu Workflow](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/main_menu_workflow.png)
* that image shows the menus and submenus workflow of main screen.
 
 
## HUD
* The out of combat HUD shows only the minimum and necessary information (health and mana). This is displayed with color bars in the camera left.

![Out of combat HUD](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/ingame_hud_design.png)
 
* In the inventory is show the faces of all four characters (you can choose which one to saw by clicking in them). Also is show the full body image of the selected character with all he's stats. This screen is static.

![Inventory HUD](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/armament_interface_design.png)
 
* In combat is important to know more precisely the health of the characters and enemies, here showned in a bigger format. Allies bars are displayed in the left part, and enemies ones in the right.

![Combat HUD](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/battle_hud_design.png)
 
 
## Pause
Our pause menu is simple and easy to undestand. This one shows four options:
* Resume: close the pause menu.
* Save: allow to save the game.
* Options: open the options menu.
* Return to menu: return to title screen, that accion save the game automaticly.
 
![Pause Menu](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/pause_design.png)
* the pause menu will be displayed in the middle of the screen.
 
The workflow of the pause menu is the same of the main menu.
It's important to say that while in combat the pause menu only have the resume option, prohibiting the player to skip the battle.
 
 
# Similar UI
To design our user interface we follow different ideas of other games.

* Reference of in combat hud FFVII (original one). We made a simple and clear combat interface to make much easier for new players to be introduced in turn-based games.

![FF7](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/ff7_reference.png)
 
* Reference for inventory interface Dark Souls. A system that allows you to buff your basic stats by simply adding a few items. That allow the player to create a custom build and make the game replayable.

![DS](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/ds_reference.png)
 
* Reference of main menu Soma. As all our menus is simple and minimalistic, to not charge the player with lots of imformation.

![Soma](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/soma_reference.png)
