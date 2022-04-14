## Index

* [Audio Bible](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible)
   * [Description](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Description) 
      * [Sound](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Sound)
      * [Music](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Music)
   * [References](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#References)
   * [Implementation](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Implementation)
   * [Samples](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Samples)
      * [Music](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Music-1)
      * [Units](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Units)
      * [UI](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#UI)
      * [Dialogue](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Dialogue)
   * [Technical Guidelines](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#Technical-Guidelines)

[<< Return Home](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki)


# Description

All the sounds we use will be medieval/fantasy themed, the aspects where it will change will be in the combat theme, which will be more chaotic so that the player can enjoy more of the frenzy of battle.

We also consider that the audio in a video game is an essential part since it can be used in many ways, so we will try to make the player notice that the music and sounds are "telling" him something as he progresses.

## Sound

The sounds will be present throughout the game and will be of great importance so that the player can know what is happening in the game. For example in combat if the player misses a hit he can tell just from the sound.

## Music

The music will accompany the player in each room of the game, whether in the menu, gameplay, combat or even in the credits. It will help the player enter the game universe and manage their emotions while playing.

# References

Our reference in terms of audio is based above all on games like Final Fantasy in which its theme is medieval/fantasy rpg. With quiet music in the background and something more chaotic when we enter a fight.

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)

# Implementation

* **Layer 0:** Here we will introduce all the background music, as well as the menu, gameplay, combat and credits.
* **Layer 1:** All the sounds of the user interface, at a low volume because they are not as relevant to the player.
* **Layer 2:** This layer is for the sounds of the protagonists and enemies, they will be at a higher volume than the previous layer.
* **Layer 3:** This layer is only to implement the sounds of the dialogue and some that help the player to know which direction to go.

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)

# Samples

_All these files are susceptible to changes during the development of the video game._

## Music

Menu theme - [Tranquil Fields (Eastern)](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/Music/menu.ogg)
* It will sound while the player navigates through the menu.

Town 1 Theme - [Tavern Loop One](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/Music/gameplay.ogg)
* Replace the menu music when the player starts playing.

Town 2 Theme - [Magic Tavern](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/develop/Imperial_Fall/Output/Assets/audio/music/town2.ogg)

Battlefield Theme - [Fairy Of The Forest](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Imperial_Fall/Output/Assets/audio/music/zone2.ogg)

Dungeon Theme - [Might & Magic](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Imperial_Fall/Output/Assets/audio/music/zone3.ogg)

Forest Theme - [Enchanted Forest](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/develop/Imperial_Fall/Output/Assets/audio/music/forest.ogg)

Outside Castle Theme - [Celtic Atmosphere](https://github.com/VoZeS/NautilusStudiosProjectII_RPG/blob/develop/Imperial_Fall/Output/Assets/audio/music/outside_castle.ogg)

Inside Castle Theme - [War Shout](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/develop/Imperial_Fall/Output/Assets/audio/music/inside_castle.ogg)

Combat theme - [Into Battle](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/Music/combat.ogg)
* Will sound when the player enters combat.

Boss Theme - [Lord Of The Riffs](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/Music/boss.ogg)
* Replaces the combat music when the player fights the boss.

Credits Theme - [Passage Of Time](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/Music/credits.ogg)
* It will sound when the credits are selected. 

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)

## Units

All units will have sounds when moving, spawning and attacking, whether friendly or enemy. Also, controllable characters will have custom sounds when they perform a special attack/skill. 

Here are some of the basic sounds that we will implement:

* [Footsteps](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/footsteps.wav)

* [New Mission](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/new_mission.wav)

* [Reward](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/reward.wav)

* [Sword hit](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/sword_hit.wav)

* [Sword kill](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/sword_kill.wav)

* [Sword miss](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/sword_miss.wav)

* [Fireball](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/wizard_fireball.wav)

* [Lose](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/lose.wav)

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)

## UI

[Menu switch](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/menu_switch.wav)
* When the player navigates through the menu and selects the different options. 

[Menu enter](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/menu_enter.wav)
* When the player scrolls through the menu and presses enter on an option.

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)

## Dialogue

When a dialogue is opened, a sound will be played simulating the character speaking while the letters appear.

[Blip sound 1](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/blip1.wav)

[Blip sound 2](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/Audio/FX/blip2.wav)

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)

# Technical Guidelines

The audio file formats that we will use will be .wav for fx and .ogg for music. The main program that we will use in the case of retouching some audio will be Audacity.

[↑ Top of page](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Audio-Bible#index)