A global class that is the nucleus of the Inventory System.

Docs:

Fields:
 - List<Item> items
 - InventorySlot currentlySelected

Functions:
 - GetInventory - Returns global instance of Inventory class
 - HasItem(int ID) - returns a boolean based on if items contains an Item with the given ID
 - GetItem(int ID) - returns an Item based on the given unique ID.
 - AddItem(Item) - Will add an item to the items list
 - RemoveItem(int ID) - Will remove an item from the items list
 - SelectItem(InventorySlot) - Will select an item in the Inventory based on the given ID.

