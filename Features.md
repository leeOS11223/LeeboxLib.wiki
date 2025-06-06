## Create a new Room

```cs
LeeboxManager.Initialize("https://leebox.hereticalstudios.co.uk/api");
Room room = await LeeboxManager.CreateRoom(MaxPlayers:10);
Console.WriteLine($"Room created with ID: {room.ID}.");
```

## Pull the room data, for example like which players are in the room

```cs
await room.SyncRoomData(); // pull from the server

// for example we can see who is in the room
foreach (Player player in room)
{
    Console.WriteLine($"Player ID: {player.playerId}, Player Name: {player.playerName}");
}
```

## Lock the room
This stops players from being able to join, but doesn't stop rejoining.
```cs
await room.SetLocked(state:true);
```

## Say / Broadcast
![image](https://github.com/user-attachments/assets/02b1e19e-a3d2-44f9-90e1-b5daf645c5db)

## Text Question
![image](https://github.com/user-attachments/assets/4b63a36e-de63-43c3-a644-766c513b9e64)

## Multiple Choice
![image](https://github.com/user-attachments/assets/a98eb703-df33-4201-919c-9892b823b39c)

## Drawing
![image](https://github.com/user-attachments/assets/caf4f5fc-ce9f-4aaf-9f94-935fe3b5707d)

## Top Image
![image](https://github.com/user-attachments/assets/213a039e-7df1-444b-b10d-996140d3a0df)
