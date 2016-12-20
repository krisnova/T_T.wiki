## Plugin Architecture

### Handler 

The lowest level of the plugin architecture is a `net/http` style Handler:

```go
type Handler interface {
  HandleIRC(ctx context.Context, msg Message, w ResponseWriter)
}
```

By default, the bot has one `Handler` that gets every message:

```go
ircB0t.Launch(ctx, myHandler)
<-ctx.Done()
```

### Plugins

The next layer of the plugin architecture is the `Plugin` interface and `Rule` interface:

```go
type Plugin interface {
  Rules() []Rule
}
```

```go
type Rule interface {
  TestRule(msg Message) bool
}
```

### Routing messages

There is a `Mux` that is designed to route messages based on the Plugin rules:

```go
mux := T_T.NewMux()
mux.RegisterPlugin("contains", &ContainsHandler{})
ircB0t.Launch(ctx, mux)
<-ctx.Done()
```

The `ContainsHandler` must implement both `Plugin` and `ServeIRC`. 

The `Mux`er contains a list of rules and tests the message against each rule to determine which `ServeIRC` functions to invoke.

## Discussion

 * Sheena - Does not look like this design fits with the current config.