RoomManager is the global class responsible for handling the core of the room data and functionality.

Docs:

Fields:
- Rooms<GameObject> - A list of all the rooms. Can only be added in editor.
- currentRoom (Room) - A reference to the current room
- startingRoom(GameObject) - First room the game loads.

Functions:
- GetManager - Returns a global instance of the RoomManager
- GetRoom (String name) - Returns a room with the given name in the rooms list.
- LoadRoom(String name) - Will load the scene for a room by the given name
- LoadRoom(Room) - Will load the scene for a room by the given room.