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

### Everyone
```cs
await room.Broadcast("Hello, this is a test message from the game!");
```
### Individual
```cs
await player.Say($"Hello {player.playerName}!");
```

## Text Question
![image](https://github.com/user-attachments/assets/4b63a36e-de63-43c3-a644-766c513b9e64)

### Everyone
```cs
foreach (KeyValuePair<Player, string> v in await room.AskAll("What is your favorite color?",6))
{
    Console.WriteLine($"Player: {v.Key.playerName}, Response: {v.Value}");
}
```
### Individual
```cs
Console.WriteLine(await player.Ask("What is your favorite food?"));
```

## Multiple Choice
![image](https://github.com/user-attachments/assets/a98eb703-df33-4201-919c-9892b823b39c)

### Everyone
```cs
foreach (var v in await room.OptionAll("option question?", new string[] { "A", "B" }, new string[] { "A.png", "B.png" }))
{
    Console.WriteLine($"Player: {v.Key.playerName}, Response: {v.Value}");
}
```
### Individual
```cs
Console.WriteLine(await player.Option("What is your favorite animal?", new string[] { "Dog", "Cat" }, new string[] { "Dog.png", "Cat.png" }));
```

## Drawing
![image](https://github.com/user-attachments/assets/caf4f5fc-ce9f-4aaf-9f94-935fe3b5707d)

### Everyone
```cs
foreach (var v in await room.DrawAll("Draw a fish"))
{
    Console.WriteLine($"Player: {v.Key.playerName}, Response: {v.Value}");
}
```
### Individual
```cs
Console.WriteLine(await player.Draw("Draw a cat"));
```

## Top Image
![image](https://github.com/user-attachments/assets/213a039e-7df1-444b-b10d-996140d3a0df)

### Everyone
```cs
await room.SetImage("cat.jpg");
```
### Individual
```cs
await player.SetImage($"cat.webp");
```
