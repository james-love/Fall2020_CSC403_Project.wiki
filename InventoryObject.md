# InventoryObject.cs
Abstract class for all objects to be used in the inventory.=
***

## Class Variables:
* IsStackable (boolean)
* IsExhaustible (boolean)
* Count (int)
* img (Image)
## Methods:
* Add(int addCount): Adds addCount to Count
* Remove(int removeCount): Removes removeCount from Count
* TypeOf(InventoryObject other): Returns if other is an instance of the same class
* IsWeapon(): Returns if this class implements the IWeapon interface.
* Stack(InventoryObject other): Adds other's count to this object's' count
* Effect(Player player): Applies this object's effect to the player.