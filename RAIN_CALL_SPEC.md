# Rain-Call Boundary Design

This is a living design note, not a frozen specification.

Rain-Call defines two native boundaries:

```text
RAIN.FALL
  Redis protocol -> Moonquakes

RAIN.CALL
  Moonquakes -> Redis command execution
```

`RAIN.CALL` is implemented through a backend interface:

```text
RAIN.CALL(cmd, ...)
  -> raincall_Backend.call()
  -> raincall_Reply
  -> Moonquakes Lua value
```

Backends do not push directly onto the Moonquakes stack. Every backend returns `raincall_Reply`, and the common Rain-Call layer converts that reply to Lua.

## Naming Convention

Rain-Call follows the Lua C API naming convention. This puts Rain-Call in the same family as Lua and Moonquakes, so a `raincall_State *R` reads naturally next to a `mq_State *L`.

| Category | Rule | Examples |
|---|---|---|
| Types | `raincall_PascalCase` | `raincall_State`, `raincall_Backend`, `raincall_Reply`, `raincall_ReplyType` |
| Functions | `raincall_snake_case` | `raincall_open`, `raincall_install`, `raincall_install_state`, `raincall_close`, `raincall_reply_free` |
| Constants and macros | `RAINCALL_UPPER_SNAKE` | `RAINCALL_VERSION`, `RAINCALL_REPLY_STATUS`, `RAINCALL_REPLY_ARRAY` |

The mixed `snake + PascalCase` shape of type names is intentional. It is the same dialect Lua uses for `lua_State` and `lua_CFunction`, and Moonquakes uses for `mq_State`. The prefix marks the namespace; the leading capital marks the type position.

New public types and functions added to `raincall.h` must follow these three rules.

## Command Surface

`RAIN.FALL` is the only Rain-Call source-entry command. It accepts a Lua source body and runs it through Moonquakes:

```text
RAIN.FALL <lua-source> [arg...]
```

The script body is identified internally by SHA1 to avoid repeated Lua compilation. This cache is not exposed to the protocol. There is no SHA shortcut form, no `SCRIPT LOAD` equivalent, and no named function registry.

Named-function management (`RAIN.LOAD` / `RAIN.RUN` / `RAIN.DROP` / `RAIN.LIST`) is deferred until a concrete use case appears, typically either client/server bandwidth pressure or replication-as-data.

`RAIN.CALL` remains reserved for the Lua-side Redis command boundary and is not a Redis protocol command.

## Backends

Rain-Call currently has two Redis command backends:

```text
TCP backend
  hiredis redisReply
  -> raincall_Reply
  -> Moonquakes Lua value

in-process backend
  Redis internal client reply buffer
  -> CallReply
  -> raincall_Reply
  -> Moonquakes Lua value
```

The TCP backend is for standalone Moonquakes development and external Redis targets.

The in-process backend is for the Redis fork. It executes commands through an isolated internal Redis client and must not reuse the outer Redis client context.

## Redis Lua Compatibility

Rain-Call does not preserve Redis Lua 5.1 scripting compatibility by default. It defines a Rain-Call-native boundary instead.

| Item | Redis Lua 5.1 | Rain-Call |
|---|---|---|
| Redis command | `EVAL`, `EVALSHA` | `RAIN.FALL` |
| Lua runtime | Lua 5.1 | Moonquakes / Lua 5.4 |
| Redis call API | `redis.call(...)` | `RAIN.CALL(...)` |
| Compatibility goal | Redis scripting compatibility | Rain-Call native boundary |
| Script args | `KEYS`, `ARGV` | source varargs: `...` |
| Redis execution context | Redis script engine client | isolated internal client backend |
| Reply path | Redis Lua conversion | `CallReply -> raincall_Reply` |
| Error behavior | `redis.call` / `redis.pcall` | `RAIN.CALL` only |
| Original Lua globals | Redis scripting globals | not preserved by default |
| Lua version semantics | Lua 5.1 | Lua 5.4 |

Reply path:

```text
Redis Lua 5.1:
  Redis reply
  -> Redis Lua conversion
  -> Lua value

Rain-Call:
  Redis reply
  -> CallReply
  -> raincall_Reply
  -> Lua value
```

Error behavior:

```text
Redis Lua 5.1:
  redis.call(...) raises
  redis.pcall(...) returns an error value

Rain-Call:
  RAIN.CALL(...) raises
  RAIN.PCALL does not exist yet
```

## Reply Conversion

The current conversion target is:

```text
Redis status        -> Lua string
Redis string        -> Lua string
Redis nil / null    -> Lua nil
Redis integer       -> Lua integer
Redis double        -> Lua number
Redis boolean       -> Lua boolean
Redis array         -> Lua array table
Redis set           -> Lua array table, order is not semantic
Redis push          -> Lua array table
Redis attribute     -> Lua array table
Redis map           -> Lua array of { key = ..., value = ... } pairs
Redis verbatim      -> Lua string
Redis bignum        -> Lua string
Redis error         -> Lua error
```

`Redis error -> Lua error` is intentional. `RAIN.CALL` should not make Redis command failures look like normal values by default.

## Map Representation

Redis maps are represented as a Lua array of pair tables:

```lua
{
  { key = "server", value = "redis" },
  { key = "proto", value = 3 },
}
```

This is deliberate for now.

Moonquakes currently has indexed table writes and field writes in the C API:

```c
mq_seti(L, table_index, n);
mq_setfield(L, table_index, "field");
```

It does not yet have a general table assignment API suitable for arbitrary Lua keys:

```c
mq_settable(...)
```

Until that exists, pair arrays preserve map order and avoid inventing lossy string-key behavior.

## Error Behavior

Redis error replies become Lua errors.

Example:

```lua
RAIN.CALL("INCR", "not-an-integer")
-- raises a Lua error with the Redis error text
```

This keeps `RAIN.CALL` close to Redis' `redis.call(...)` failure behavior, while remaining Rain-Call-native.

A future `RAIN.PCALL` may return errors as values, but it is not part of the current surface.

## In-Process Command Policy

The in-process backend uses an isolated internal client:

```text
RAIN.CALL(cmd, ...)
  -> internal Redis client
  -> lookupCommand / policy checks
  -> call()
  -> capture RESP reply
  -> CallReply
  -> raincall_Reply
  -> Lua value
```

The v0 policy rejects:

```text
recursive Rain-Call commands
Redis scripting commands
transactions
blocking commands
pub/sub commands
administrative commands
connection management
module commands
authentication commands
database selection
internal Redis commands
commands marked NOSCRIPT
commands marked NO_MULTI
commands marked BLOCKING
commands marked ADMIN
commands marked PUBSUB
```

Command policy is enforced before Redis command execution.

## Sandbox Policy

`RAIN.FALL` runs user-supplied Lua source. Moonquakes is a neutral Lua 5.4 runtime, so the Rain-Call host is responsible for selecting which Lua 5.4 standard library surface is exposed inside `RAIN.FALL`.

The `mq_` C API is treated as frozen at Lua 5.4 semantics. The policy below is the Rain-Call decision about what the `RAIN.FALL` body can reach.

### Allowed

Exposed unchanged:

```text
string.*           (full)
table.*            (full)
math.*             (except random, randomseed)
utf8.*             (full)
coroutine.*        (full)
string.pack, string.unpack, string.packsize
table.move
collectgarbage("collect"), collectgarbage("count")
assert, error, pcall, xpcall
ipairs, pairs, next, select, type
tostring, tonumber
setmetatable, getmetatable
rawget, rawset, rawequal, rawlen
_G, _VERSION
<close>, <const>, __close and other metamethods
```

### Host-provided substitutes

Native Lua functions are removed and replaced by Rain-Call host capabilities:

```text
print                                  -> RAIN.LOG(level, msg)
math.random, math.randomseed           -> Lua API unchanged, but seeded
                                          deterministically at RAIN.FALL entry
os.time, os.clock, os.date, os.difftime -> RAIN.TIME() returning {sec, usec},
                                          matching the Redis TIME command
```

### Denied

The corresponding globals are set to `nil` after stdlib initialization:

```text
io.*                  (file I/O)
os.execute, os.exit, os.remove, os.rename, os.tmpname,
os.getenv, os.setlocale
debug.*               (introspection, hook installation)
package.*             (loadlib, path, cpath, preload, searchers)
require
loadfile, dofile
load, loadstring
collectgarbage("stop" | "restart" | "step" | "setpause" |
               "setstepmul" | "isrunning" | "generational" |
               "incremental")
warn
string.dump
bit32                 (not shipped; Lua 5.4 has native bitwise operators)
cjson, cmsgpack       (not shipped in v0; revisit after Phase V)
```

### Rationale

```text
no file system         io.*, os.execute / remove / rename, loadfile, dofile
no OS process control  os.exit, os.execute, os.getenv, os.setlocale
no foreign code load   package.*, require, load, loadstring, string.dump
no sandbox escape      debug.*, collectgarbage modes
no nondeterminism      random and time routed through host APIs
no incidental output   print routed through RAIN.LOG; warn denied
```

Redis state is the only authoritative side-effect surface for `RAIN.FALL`. Capabilities that bypass Redis state are out of scope.

## Open Questions

These are intentionally not fixed yet:

- Should Redis maps become keyed Lua tables after Moonquakes gains `mq_settable`?
- Should verbatim strings become tagged Lua tables with format metadata?
- Should bignums become tagged Lua tables instead of strings?
- Should RESP3 attributes be preserved separately instead of represented as array-like data?
- Should RESP3 push replies be accepted through `RAIN.CALL`, ignored, or rejected?
- Should a future `RAIN.PCALL` return Redis errors as structured values?
- How should `RAIN.FALL` propagate to AOF and replication: body propagation, effects propagation, or undefined for now?

## Current Bias

Favor simple, predictable Lua values first.

Do not preserve every RESP3 semantic until a concrete Rain-Call use case needs it. The immediate goal is command execution through a stable host boundary:

```text
RAIN.CALL(cmd, ...)
  -> backend
  -> raincall_Reply
  -> Lua value
```
