# Internal Documentation
***

# Game table
You can access basic functions with `Game` table.
| Function | Description |
| ------------- |:-------------:|
| [SendPacket](#SendPacket) | Sends a text packet to the server |
| [SendPacketRaw](#SendPacketRaw) | Sends a [TankUpdatePacket](#TankUpdatePacket) to the server |
| [ProcessTankUpdatePacket](#ProcessTankUpdatePacket) | Emulates a [TankUpdatePacket](#TankUpdatePacket) from the server |
| [EmulateVarList](#EmulateVarList) | Emulates [VariantList](#VariantList) from the server |
| [GetLocal](#GetLocal) | Returns NetAvatar if exists, otherwise `nil`|
| [GetWorld](#GetWorld) | Returns World if exists, otherwise `nil`|
| [GetItem](#GetItem) | returns ItemInfo if exists, otherwise `nil`|
| [SetFPSLimit](#SetFPSLimit) | Sets game's max FPS limit to X |
 
# Callbacks
| Function | Description |
| ------------- |:-------------:|
| [Create](#Create) | Creates a callback for certain function |
| [Remove](#Remove) | Removes certain function|
 
# Timer
| Function | Description |
| ------------- |:-------------:|
| [Create](#TimerCreate) | Creates a timer with certain call interval |
| [Remove](#TimerRemove) | Removes certain timer|
 
***

 
# SendPacket
```Game.SendPacket(type, text)```

Sends a text packet to the server.

Example usage:
```lua
Game.SendPacket(2, "action|input\ntext|Hello World!")
```

# SendPacketRaw
Sends a [TankUpdatePacket](#TankUpdatePacket) to the server. Takes [packet](#packet) as parameter.

Example usage:
```lua
local packet = TankUpdatePacket()
Game.SendPacketRaw(packet)
```

# ProcessTankUpdatePacket
Emulates a [TankUpdatePacket](#TankUpdatePacket) from the server

Example usage:
```lua
local packet = TankUpdatePacket()
Game.ProcessTankUpdatePacket(packet)
```

# GetLocal
Returns [NetAvatar](#NetAvatar) if exists, else `nil`

Example usage:
```lua
local player = Game.GetLocal()
if player then
   player.name = "`6@Hamumu" -- Changes your player name to Hamumu
end
```

# GetWorld
Returns [World](#World) if exists, else `nil`

Example usage:
```lua
local world = Game.GetLocal()
if world then
   print(world.name) -- Prints world name
end
```


# GetItem
Returns [ItemInfo](#ItemInfo) if exists, else `nil`

Example usage:
```lua
local item = Game.GetItem(242) -- 242 is World Lock
if item then
   print(item.name) -- Prints item name
end
```

# SetFPSLimit
Set max FPS for game, also depends on your screens refresh rate.

Example usage:
```lua
Game.SetFPSLimit(144)
```


