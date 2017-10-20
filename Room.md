Room represents an entire room. Will hold information for the associated scene. Can be locked.

Docs:

Fields:
- roomName (String) - the name which must be the same as the scenes name
- locked (boolean) - determines whether or not the player can enter the room
- canvas (GameObject) - Reference to its scenes Canvas. Will be null until FindCanvas() is called.

Functions:
- FindCanvas - Looks for all GameObjects with the Tag "Canvas", check if it's in its scene and sets canvas to it.