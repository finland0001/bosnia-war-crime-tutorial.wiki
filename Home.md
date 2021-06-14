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
 
 
# SendPacket
```Game.SendPacket(type, text)```

Sends a text packet to the server.

Usage:
```lua
Game.SendPacket(2, "action|input\ntext|Hello World!")
```

# SendPacketRaw
Sends a raw packet to the server. Takes [packet](#packet) as parameter.

Example of usage:
```lua
local packet = TankUpdatePacket()
Game.SendPacketRaw(packet)
```

# ProcessTankUpdatePacket
Emulates a [TankUpdatePacket](#TankUpdatePacket) from the server

Example of usage:
```lua
local packet = TankUpdatePacket()
Game.ProcessTankUpdatePacket(packet)
```

# GetLocal
Returns [NetAvatar](#NetAvatar) if exists, else `nil`

Example of usage:
```lua
local player = Game.GetLocal()
if player then
   player.name = "`6@Hamumu" -- Changes your player name to Hamumu
end
```

# GetWorld
Returns [World](#World) if exists, else `nil`

Example of usage:
```lua
local world = Game.GetLocal()
if world then
   print(world.name) -- Prints world name
end
```


# GetItem
Returns [ItemInfo](#ItemInfo) if exists, else `nil`

Example of usage:
```lua
local item = Game.GetItem(242) -- 242 is World Lock
if item then
   print(item.name) -- Prints item name
end
```



