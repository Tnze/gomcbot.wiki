# Simple Events
After you `go g.HandleGame()`, you have to get event channel by `events := g.GetEvents()` and receive Events from `events`. The `events` hasn't buffer so **if you don't receive Event, game handler will be block**.  

Generally, you should handle events after you go `g.HandleGame()` like this:
```go
for e := range events {
	switch e {
	case mb.PlayerSpawnEvent:
		fmt.Println("Player is spawn!")
	case mb.PlayerDeadEvent:
		fmt.Println("Player is dead")
	default:
		fmt.Println("Other event: ", e)
	}
}
```

# Chat Event
Chat message is not sending by previous. However, if you want to handle chat messages, you should set a callback function:
```go
game.SetChatCallBack(func(msg gomcbot.ChatMsg, pos byte) {
	if pos == 0 {
		fmt.Println(msg)
	}
})
```
The pos can be 0, 1 or 2. It tells where client should display this message: 
 - 0: chat (chat box)
 - 1: system message (chat box)
 - 2: game info (above hotbar) 
 
Call `msg.String()` to get and save the string of msg with ANSI escape code. On Linux/MacOS X, just print it and it'll show the color and font. On Windows, you may be need `github.com/mattn/go-colorable` to support it.

# Sound Event
Like Chat, the sound played event is also a callback. To set a sound callback function, use 
```go
func (g *Game) SetSoundCallBack(handler func(sound int32, x, y, z float64, Volume, Pitch float32))
```
For sound id, see: https://pokechu22.github.io/Burger/1.13.2.html#sounds  
- x, y, z is the position the sound played.  
- Volume is the volume of the sound.  
- Pitch is the direction of the sound.  