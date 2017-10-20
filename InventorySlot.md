InventorySlot is mainly for UI and Input purposes and represents an inventory slot on the UI,

Docs:

Fields:
- isEnabled (boolean) - based on whether the slot is enabled or not.
- image (Sprite) - the icon image which is showed in the UI slot.
- item (Item) - the icon the slot has. Will be null until InventorySlot has been initialized by displaying item.

Functions:
- Display(Item) - Displays slot with given item
- Select - Tells the Inventory class to select this instance of InventorySlot.