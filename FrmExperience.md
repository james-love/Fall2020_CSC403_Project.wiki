# FrmExperience.cs
Popup UI frame used to increase players levels in the Stats class using the experience stored in the inventory.
***

## Class Variables:
* allocatedExperience (int)
* experience (Experience)
* player (Player)
## Methods:
* rBtnAttack_CheckedChanged(): Changes radio button rBtnAttack to true.
* rBtnDefence_CheckedChanged(): Changes radio button rBtnDefence to true.
* AllocatedExperience_ValueChanged(): Updates allocated experience based on user input.
* ApplyExperience_Click(): Applies experience to the skill of the selected radio button.