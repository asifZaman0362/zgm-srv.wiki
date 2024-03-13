# Rooms
Games run inside rooms which can either be open to the public, or private, customised rooms with code based invite-only joining.
Rooms implement `actix::Actor` and are hence concurrency enabled. `Game`s are owned by their parent rooms and run on that Room's `actix::Context`.
Rooms are spawned by the `Server` and can be available for public matchmaking, or code based invite-only joining. `Game`s can be configured
using the room's configuration options thus allowing for customised game rules.