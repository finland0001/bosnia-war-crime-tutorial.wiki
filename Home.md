# Internal Documentation
***

# Game table
You can access basic functions with `Game` table.
| Function | Description |
| ------------- |:-------------:|
| [SendPacket](#SendPacket) | Sends a text packet to the server |
| [SendPacketRaw](#SendPacketRaw) | Sends a raw packet to the server |
| [ProcessTankUpdatePacket](#ProcessTankUpdatePacket) | Emulates a [TankUpdatePacket](#TankUpdatePacket) from the server |
| [EmulateVarList](#EmulateVarList) | Emulates VariantList from the server |
| [GetLocal](#GetLocal) | Returns NetAvatar|
| [GetWorld](#GetWorld) | Returns user's world |
| [GetItem](#GetItem) | Returns ItemInfo|
| [SetFPSLimit](#SetFPSLimit) | Sets max framerate |
 
 
# SendPacket
```Game.SendPacket(type, text)```

Sends a text packet to the server.

Usage:
```lua
Game.SendPacket(2, "action|input\ntext|Hello World!")
```

# SendPacketRaw
Sends a raw packet to the server. Takes [packet](#packet) as parameter.

Usage:
```lua

```
