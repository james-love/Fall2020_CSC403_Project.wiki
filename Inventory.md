# Inventory.cs
The player's inventory; contains InventoryObjects.
***

## Class Variables:
* MaxInventorySize (int)
* inventory[] (InventoryObject)
## Methods:
* GetInventory: Returns the objects in inventory as an array
* AddToInventory: Adds an InventoryObject to the inventory
* AddWeaponToInventory: Adds an IWeapon to the inventory
* IndexOfObjectType: Returns the index of an existing class of object in the inventory
* GetInventoryObject: Returns the object at the passed in index
* RemoveInventoryObject: Removes the passed in object or index from the inventory
* UseInventoryObject: Calls the Use function of the object at the passed index on the player
* GetWeapons: Returns a List of all IWeapons in the inventory