## Message Structure

The message structure is the object for each message:

```go
type Message struct {
  Body string // The body of the message.
  Room *Room  // The room this message came from, if not a direct message.
  User *User  // User object
}
```

## Room Structure

The Room structure defines an IRC room:

```go
type Room struct {
  Name string // Name of the room
}
```

The room structure allows querying users and other stateful
room details:

```go
var room Room
users, _ := room.Users()
topic, _ := room.Topic()
```

## User Structure

The User structure defines an IRC user.

```go
type User struct {
  Username string // Name of user
  SourceIP string // IP address of the user
}
```

The user as a structure provides the ability of the system
to verify users:

```go
var msg Message
...
if msg.User.Authenticated() {
  // user is authenticated with the IRC server and/or bot
}
```

