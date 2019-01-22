> This guide shows how do you create a fishing robot using gomcbot.
After you [join a server](https://github.com/Tnze/gomcbot/wiki/Join-a-server), use `g.UseItem(true)` to swing your rod (which hold in hand beforehand). Then listening the sound of fish hooked and call `g.UseItem(true)` again to reel-in.
```go
for e := range events { //Reciving events
	switch e {
	case mb.PlayerSpawnEvent:
		fmt.Println("Player is spawn! start fishing!")
		go func() {
			g.SetSoundCallBack(func(s int32) {
				if s == 184 { // 184 is the sound of fish hooked
					g.UseItem(true) //reeling
					time.Sleep(time.Millisecond * 500)
					g.UseItem(true) //swing
				}
			})
			g.UseItem(true) //swing
		}()
	}
}
```
After preparing fishing (look at water and hold a fishing rod), quit game and run the code. You could join with another account to check if robot is work.

![fishing machine is not needed](./2019-01-22_23.09.23.png)