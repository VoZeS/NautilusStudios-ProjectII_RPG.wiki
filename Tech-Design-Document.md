_This document must be updated with new features and code organization_

# Index
* [Tech Design Document](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document)
   * [Introduction](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#introduction)
   * [Technical Goals](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#technical-goals)
   * [Technical Risks](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#technical-risks)
   * [Code Style Guidelines](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#code-style-guidelines)
   * [External Libraries](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#external-libraries)
   * [External Tools](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#external-tools)
   * [Performance Budgets](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#performance-budgets)
   * [Delivery Platform and Requirements](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki/Tech-Design-Document#delivery-platform-and-requirements)

[<< Return Home](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/wiki)ç

# Introduction
This is the Tech Desing Document for Imperial Fall. We will develop this project using C++ and SDL

# Technical Goals
- RPG game with isometric view and turn  based combat.
- Diferent characters, all managed by the player and with the same camera.
- Skill tree

![](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/pokemon_reference.png)

# Technical Risks
- Dificulties with the collisions (using Box2D and Tiled)
- Problems related with the turn system implementation
- Errors caused by memory leaks

# Code Style Guidelines
- Naming rules: Every #define must be in capital letters: #define MAX_HP 300

- File Names: Every game-related file must be named using capitals and underscores instead of periods or spaces or slashes: asset_plant

# External Libraries
- SDL for graphics
- Box2D for collisions

![](https://github.com/VoZeS/NautilusStudios-ProjectII_RPG/blob/main/wiki_images/box2d_logo.png)

# External Tools
- Photoshop: Version 
- ToonBoom: Version
- Tiled: Version

# Performance Budgets
The game runs at 60 frames per second.

# Delivery Platform and Requirements
PC, with mouse and keyboard or gamepad.
