> This guide shows how do you create a fishing robot using gomcbot.  

After you [join a server](https://github.com/Tnze/gomcbot/wiki/Join-a-server), use `g.UseItem(true)` to swing your rod (which hold in hand beforehand). Then listening the sound of fish hooked and call `g.UseItem(true)` again to reel-in.  
The complete code can be found [here](https://gist.github.com/Tnze/c414ef6ec775eaa9ccc82ea8e952884e).
```go
for e := range events { //Reciving events
	switch e {
	case mb.PlayerSpawnEvent:
		fmt.Println("Player is spawn! start fishing!")
		go func() {
			g.SetSoundCallBack(func(s int32, x, y, z float64, v, p float32) {
				if s == 184 { // 184 is the sound of fish hooked
					g.UseItem(true) //reeling
					time.Sleep(time.Millisecond * 500)
					g.UseItem(true) //next swing
				}
			})
			g.UseItem(true) //swing
		}()
	}
}
```
After preparing fishing (look at water and hold a fishing rod), quit game and run the code. You could join with another account to check if robot is work.
> In multi-game, this robot may be effect by other angler (if they are near enough that robot can "hear" the sound their fish bits)
![fishing machine is not needed](./2019-01-22_23.09.23.png)