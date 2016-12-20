# Config Format

The configuration format has three parts: the IRC connection details, the various bot actions, and the authentication/authorization.

## IRC Connection Configuration

There is a 1-to-1 mapping between a bot and the server it connects to. 

 * `irc.server.hostname` - Hostname of the IRC server to connect to.
 * `irc.server.port` - Port of the IRC server to connect to.
 * `irc.server.tls.*` - TLS details (TODO: TBD).
 * `irc.server.defaultRooms` - Default rooms to join.

## Action Configurations

Action configurations are all custom and per-action. The common elements are:

 * `name` - Name of the action instance.
 * `action-type` - The type of the action (must be a registered plugin).

Every other field is custom per-action. 

### Example action configuration

The `contains` plugin tests the incoming message for the given strings.

```yaml
name: WhoIsKris
action-type: contains
values:
   - "!Kris"
   - "!@Kris"
response: "Kris is awesome! She runs the server around here!"
```