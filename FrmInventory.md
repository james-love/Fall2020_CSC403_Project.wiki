# FrmInventory.cs
The windows form object showing the user's inventory.
***

## Class Variables:
* inventory (Inventory)
* inventorySlots (Button[])
* player (Player)
* IsActive (bool)
## Methods:
* FrmInventory_FormClosing(): Inactivates this form.
* InitInvSlots(): Initializes the inventory objects to the UI.
* InvSlot_Click(): Processes clicks, and uses selected inventory objects.
* UpdateInventory(): Updates the UI to match inventory changes.