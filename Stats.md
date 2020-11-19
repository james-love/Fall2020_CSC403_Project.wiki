# Stats.cs
Contains the player's levels.
***

## Class Variables:
* Levels (Struct)
* * attack (int)
* * attackExp (int)
* * defence (int)
* * defenceExp (int)
* expPerLevel (int)
* Skills (enum)
* * Attack
* * Defence
## Methods:
* AddExperience(Skills skill, int exp): Adds exp to the passed skill's exp variable. Also updates levels based on expPerLevel.