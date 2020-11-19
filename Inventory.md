# Inventory.cs
The player's inventory; contains InventoryObjects.
***

## Class Variables:
* MaxInventorySize (int)
* inventory (InventoryObject[])
## Methods:
* GetInventory(): Returns the objects in inventory as an array
* AddToInventory(InventoryObject iObj): Adds an InventoryObject to the inventory
* AddWeaponToInventory(IWeapon iWep): Adds an IWeapon to the inventory
* IndexOfObjectType(InventoryObject iObj): Returns the index of an existing class of object in the inventory
* GetInventoryObject(int index): Returns the object at the passed in index
* RemoveInventoryObject(int index/InventoryObject iObj): Removes the passed in object or index from the inventory
* UseInventoryObject(int index): Calls the Use function of the object at the passed index on the player
* GetWeapons(): Returns a List of all IWeapons in the inventory