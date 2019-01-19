To send chat message, simply call `func (g *Game) Chat(msg string) error`, but don't send a msg too long (longer than 256).  

Here is a example to send a serious of emmm.
```go
package main

import (
	"fmt"
	mb "github.com/Tnze/gomcbot"
	"time"
)

func main() {
	p := mb.Auth{
		Name: "Mi_Xi_Xi",
		UUID: "ff7a038f-265c-4d42-b0cf-04c575896469",
	}

	g, err := p.JoinServer("localhost", 25565)
	if err != nil {
		panic(err)
	}

	events := g.GetEvents()
	go g.HandleGame()

	for e := range events {
		switch e {
		case mb.PlayerSpawnEvent:
			fmt.Println("Player is spawn!")
			// only send chat messages after you spawn! emmmmmm
			go sendemmm(g)
		}
	}
}

func sendemmm(g *mb.Game) {
	msg := "em"
	for i := 0; i < 20; i++ {
		msg += "m"

		err := g.Chat(msg)
		if err != nil {
			return
		}
		time.Sleep(time.Second)
	}
}

```