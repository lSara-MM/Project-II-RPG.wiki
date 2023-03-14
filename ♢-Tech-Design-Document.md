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