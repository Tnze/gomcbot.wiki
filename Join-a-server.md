# To join a online server
```go
package main

import (
	// mb "github.com/Tnze/gomcbot"
	auth "github.com/Tnze/gomcbot/authenticate"
)

func main() {
	//Login
	resp, err := auth.Authenticate("email", "password")//change this to your own account
	if err != nil {
		panic(err)
	}
	Auth := resp.ToAuth()

	//Join server
	g, err := Auth.JoinServer("localhost", 25565)
	if err != nil {
		panic(err)
	}

	//Handle game
	err = g.HandleGame()
	if err != nil {
		panic(err)
	}
}
```

# To join a offline server
Previous code can join both online and offline mode server, but to joining a offline server, you don't need an account by following :
```go
package main

import (
	mb "github.com/Tnze/gomcbot"
)

func main() {
	p := mb.Auth{
		Name: "YourGameName",
		UUID: "YourUUID",
	}

	game, err := p.JoinServer("localhost", 25565)
	if err != nil {
		panic(err)
	}
	
	err = game.HandleGame()
	if err != nil {
		panic(err)
	}
}
```