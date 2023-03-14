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

    - Town 

    - Dungeon 1

8. Coding rules

9. Mechanics 

10. AI 

11. Test Plan

# Game concept
# Development Requirements
# Schedule
# Technical Goals
# Technical Risks
## Performance budgets
# Structure 
## Carpets organization
## Naming rules
# Levels 
## Tutorial 
## Town 
## Dungeon 1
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
# Test Plan
To test all the features that we will produce for the project, the team is going to do weekly revisions to test all the features added during that sprint. Also the QA will revise and polish the code, removing bugs, memory leaks and make the code more understandable for all.