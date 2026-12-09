# Persistence: persistent `weak_map(player, t)`, what persists, schema compatibility, missing-entry defaults and entry updates, entry size limit, Persistence Behavior testing

## Mechanism: `weak_map(player, t)`

- Persistent data lives in module-scoped `var` variables of type `weak_map(player, t)`: `var PlayerData:weak_map(player, player_stats) = map{}`. A joining player's saved entries load automatically; entry writes save automatically. `t` must be persistable.
- Epic's documentation says that the compiler limits how many `weak_map` variables keyed by `player` an island may declare. Epic's release notes give the limit as six `weak_map` variables per UEFN project module. Epic's documentation also says that when the limit is reached, at least one of those variables must hold a class, so that data can still be added later.
- Only entry access exists: `PlayerData[Player]` and `set PlayerData[Player] = Value`, which are both failable. The whole map cannot be read, replaced, iterated, or measured with `.Length` (containers.md).
- A player's entries can be read and written only while that player is in the game. An entry access keyed by a player who has left is a runtime error, not a failure, and `Player.IsActive[]` tests beforehand whether the player is still in the game. Epic's documentation says that if a player's saved data fails to load, they cannot join the island, and that a failed load therefore never overwrites data.
- Module-scoped `var` variables that do not persist use `weak_map(session, t)` instead (modules.md).

## What persists

- Built-in: `logic`, `int`, `float`, `string`, `char`, and `char32`. A persisted `int` must fit 64 bits. An `array`, `map`, `option`, or `tuple` is persistable when its parts are persistable.
- `class<final><persistable>`: must be `<final>`, not `<unique>`, no parent class or interface, not parametric, every field persistable, and no `var` fields.
- `struct<persistable>`: must not be parametric, with only persistable field types. A stored value is replaced as a whole: build the changed value and write it with `set Data[Player] = Changed`. When the struct is also `<computes>`, `set Data[Player].Level = 5` compiles, although the Book says that a stored struct cannot be updated in place.
- `enum<persistable>`: a closed enum can never become open; only an open persistable enum can gain values later.
- Never persistable as field types: `any`, `comparable`, `type`, `rational`, function types, `weak_map`, and interfaces. Enums, classes, and structs that lack `<persistable>` are never persistable as field types.

## Schema compatibility

- Epic's documentation says published schemas are checked for backwards compatibility on every session launch, push, first publish, and version activation. It says an incompatible change fails to compile, no field or `weak_map` value may change type, and a struct cannot change at all. An open enum can gain values, and a class can gain fields that have defaults.
- Treat persistable schemas as permanent: prefer classes to allow field additions, and prefer open enums to allow for new values.
- Epic's documentation says that rolling a published island back to an earlier version resets the persistent data of all players.

## Missing-entry defaults and entry updates

- Always handle a missing entry with a default: look the player up; if that fails, build the default value and store it with `set`.
- A persisted class has no `var` fields, so update it by storing a new value.
- Consider how saved data will be migrated or reset. Epic's best-practices page (`https://dev.epicgames.com/documentation/fortnite/verse-persistence-best-practices`) recommends a persisted class whose fields are options that each hold one version of the data, as in `V1:?v1_player_data = false` beside `V2:?v2_player_data = false`, with only one of the fields holding a value for a player. When a player joins with data of an old version, a constructor function builds the new version from it. The new version's class can change a field's type, which a published class cannot.
- Data loads for every joining player, so keep entries small. Epic's documentation says each entry, one player's value in one `weak_map`, holds at most 256 KB, roughly 24,000 `int`s or `float`s or 200,000 characters. It says a larger save is a runtime error.
- Before saving an array or map whose size varies, test the size with `FitsInPlayerMap[Value]`: a `<decides>` function in `/Verse.org/Verse` that takes any persistable value and fails when it would not fit.
- Test persistence with Island Settings' Persistence Behavior: Import Live Data and Simulate New User. Epic's documentation says an edit session reapplies the choice on every launch. It says that a playtest session applies that choice only on a player's first join, and that only a new link code resets the saved data.

## Gotchas

- Epic's documentation wrongly gives the limit on `weak_map` variables keyed by `player` as four; Epic's release notes raised the limit to six.
- Epic's best-practices page updates a persisted class through a constructor function that copies the old value, and most of its samples wrongly write the changed fields after that constructor call. That order is a compile error: every field initializer comes before a constructor call (classes-interfaces.md).
