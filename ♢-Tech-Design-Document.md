# TDD (Tech Design Document)

# Table of contents

1. Game concept

2. Development Requirements

3. Schedule

4. Technical Goals

5. Technical Risks

    - Performance budgets

6. Structure 

    - Carpets organization

    - Naming rules

7. Levels 

    - Tutorial 

    - Fair 

    - House of Terrors

8. Coding rules

9. Mechanics 

10. AI 

11. Test Plan

# Game concept

Our project is a tactical RPG whose main pillar is its combat system, inspired by the combat system of the Darkest Dungeon, in which your objective is to escape from the circus, annihilating everyone who stands in the way, but including on your team those who also want to escape.
In the game, you will have to overcome certain dungeons to get information about the fair and about the man who hired you, along the way you will find friends, tools and equipment to become stronger, with time and practice you will end up being an expert with your new powers, enough, perhaps, to take on the Showman.
The main platform that the project will focus on is Windows.

# Development Requirements

These are the main applications we will be using in the different departments.
For programming, we will use GitHub to share code and Visual Studio to edit code, SDL and Box2D as the main engine libraries. Tiled, for making the xml map.
For the art department we will use Figma, Photoshop, Piskel and Paint.
For the audio department we will use mainly Audacity.
To help ensure the team workflow and update the advancements, we will use Trello.
And finally for main source information Google.

# Schedule

![Schedule](https://user-images.githubusercontent.com/99950345/225113134-f78aafff-fca5-40b4-9653-508f90593ef7.png)

# Technical Goals

As a team we expect to achieve some goals by the end of the development. We tried to be realistic, as we only have three months to accomplish this.
Two different dungeons, in which both have a different mechanic that affects the combat, also different level design, enemies and loot. 
14 characters divided into 5 playable characters, each one will have its own set of abilities and statistics, as well as having a background that justifies why they act the way they do. With these characters, you will be able to fight the 3 different types of enemies, in addition to being able to fight against the two bosses of the two possible dungeons.
You will be able to craft and find up to 30 different objects in addition to obtaining consumables such as potions.

# Technical Risks

Time is our main dilemma, we expect to accomplish this goals even though we have only one art manager for all the original art we want to make (characters, animations, items, backgrounds, and so on).
We also have prepared a relatively complex combat system, with so many situations, items and strategy. The risk here resides within the enemies AI and a correct flow for the player. As it is the main game pillar, we must ensure it works finely.

## Performance budgets

This game must work, at least on college computers, which are built with i7 2700k processor, integrated graphics, and 8GB of RAM DDR3 technology. That is to say a high-end computer from 10 years ago.

# Structure 
## Carpets organization

Decide how you are going to organize the carpets of the project, if all the assets are in one carpet or divide them, fx, music, code, etc.

![98](https://user-images.githubusercontent.com/99950345/225113439-c8a447cb-e792-471e-b824-418bf3c16682.png)

## Naming rules

* All the names in english
* All the assets and audio need a prefix of their type:
The music of the first dungeon is Mus_Dungeon_1
The FX will be FX_FXName
The spritesheets SS_spritesheetName
Backgrounds BG_backgroundName
Items IT_itemName
Characters CH_characterName
* Number at the end if they share name:
The music of the first dungeon is Mus_Dungeon_1
* Underscore to split the identifier and de number:
The music of the first dungeon is Mus_Dungeon_1

# Levels 
## Tutorial 

The tutorial begins when, while you go to the safe zone, an enemy attacks you, the guide, who accompanied you, teaches you your new powers and how the combat mechanics work, postures, attacks, position exchange, statistics mechanics (speed, life, among others). When you win you continue your way to the safe zone where you find the rest of the team.

## Fair

The fair is divided into several zones, among them, we have the five dungeons named on the map (house of terrors, beasts, Ferris wheel, carousel, food stall). These dungeons will have a Boss each, as well as various enemies, possible enemies, and loot. Every dungeon is predefined, not random or procedural.
The Circus, on the other hand, is the last dungeon, where the final Boss is located, your goal as a player.
The area of the shops is like a nexus, a safe area that allows you to get ready to go to any dungeon later. In this area, you can buy items, forge, sell materials, talk to NPCs, and prepare your inventory as well as your equipment for battle.

![mapa 1](https://user-images.githubusercontent.com/99950345/225113754-911366f8-14d3-412f-a7bd-0da3bccbc1fa.png)

## House of Terrors

Outside the dungeon, the Oracle will wait for you to interact with him. In exchange for a coin, he will tell you everything that is in the dungeon, accompanied by a few insults and demotivation.
In The House of Terrors there are 20 enemies and one Boss. And 14 chests with loot (“enchanted cloth”, “scrap” and the more rare “ectoplasm”). Moreover, if you explore, you will find a new member for the party (the shopkeeper)and find the specter boss that is inside, when the boss is defeated, it drops an item necessary to continue with the main story of the game.
The levels during the dungeon goes from 1 to 5, modifying the user stats.

![mapa 2](https://user-images.githubusercontent.com/99950345/225114187-a9cb68d0-800c-4a28-beaf-86b66143062c.png)

# Coding rules

- All the names must be in English.
- All the functions must start with Capital letters. If the name of the function has two or more words, the first letter of every word needs to be in capital letters.
- Variables must be without capital letters.
- Globals and constants must be in capital letters.
- Comment what is doing every function. This will be useful if we forget what is doing some function and if it is not necessary.
All the variables must have a suffix to know what type it is:

	Variables int - `variable_I`

	Variables bool - `variable_B`

- Enums must be in capital letters.
- If the code of a function is very extensive and we are going to use a part of that function several times, make that part an extra function. Example:
`void OpenSettings() // We will use it several times so to make the codification faster we make it a function.`
- Style of the code:
   - Pointers: `something* variable` 
   - Loops: 
                    `if(something)`

                    `{`

				       `Very long function`

                     `}`

`if(something)  { Very short function }`

# Mechanics 
**Out of combat**

When the player is out of the combat, the only mechanics that can do it are walk up, down, left and right. The other thing that you can do is interact with the NPC of the safe zone. And the last thing is to open chests and collect materials.
If we enter the menu, the player can equip the equipment that he has collected during the adventure. There are 8 slots that the player can equip with these objects: hat, jacket, pants, boots, 2 necklaces and 2 rings.

**In combat**

The maximum number of members of a party is 4.
At the beginning of the combat the player needs to choose between two poses for each character of the party. Depending on which pose you choose, the character will have different abilities, to be more specific, each pose has four abilities.
During combat you need to be in the right position for each attack. For melee	attacks, the character that makes the damage, need to be in the front line, and for the ranged attacks, you can be in any position if the ability doesn’t specify a position.
On a turn of one of the player characters, attack is not the only thing he can do, also he can use an item, like potions to restore the life of a member.

# AI 

Enemies AI during combat

![Uploading IA grafica.png…]()

# Test Plan

To test all the features that we will produce for the project, the team is going to do weekly revisions to test all the features added during that sprint. Also the QA will revise and polish the code, removing bugs, memory leaks and make the code more understandable for all.