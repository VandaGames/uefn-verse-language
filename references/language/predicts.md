# Predicts: the `<predicts>` effect, where predicted code starts, `<predicts>` fields and `struct<predicts>`, `dictate`, what predicted code can call, entity transforms in predicted code, when prediction turns off

Verse runs on the server. The `<predicts>` effect lets chosen methods run on a player's client as well, ahead of the server, so that the player sees and hears the result of an input without the round trip. In this file, predicted code is the code of a `<predicts>` function outside its `dictate` blocks. Epic's guide adds complete examples, a troubleshooting table, and work budgets per platform: `https://dev.epicgames.com/documentation/fortnite/execute-clientside-verse-with-predicts-in-fortnite`.

## The `<predicts>` effect

- A `<predicts>` method that is subscribed to a supported event (below) runs on a client as soon as the event happens there. The server still runs the same method and has the final say: when the client's result differs, the engine corrects that client's view to match the server.
- `<predicts>` is the specifier of the Prediction effect family (effects.md). The family's default effect is `dictates`: code that carries it runs on the server alone. `dictates` has no specifier, and every function carries it unless the function is `<predicts>`.
- `<predicts>` changes no effect of another family, so a predicted function that can fail still pairs `<decides>` with a heap specifier, as in `<predicts><decides><transacts>`.
- Predicted code calls only `<predicts>` functions and accesses only `<predicts>` fields. Code that carries `dictates` may call a `<predicts>` function.
- A method and a module-scope function can be `<predicts>`: `OnPress(Player:player, Pressed:logic)<predicts>:void`. A parametric function cannot be `<predicts>`, and neither can a method of a parametric class.
- `class<predicts>` and `interface<predicts>` are errors: among type declarations, only a struct takes the specifier (below).
- Predicted code cannot construct a class instance, call a constructor function, or use `spawn`.

## Where predicted code starts

- Epic's guide says that prediction starts at a subscription: code that runs on the server, such as a component's `OnBeginSimulation`, subscribes a `<predicts>` method to a supported event. The guide says that the subscribed function must be a method, and that its class may be a component, a `creative_device` subclass, or any other class.
- Epic's guide names the supported events:
  - The events of `input_events`, from `/Verse.org/Input`. Epic's guide says that predicted code works only with the built-in input actions of `/Fortnite.com/Input` for now. It also says that another player's input reaches a client a little late, and that the engine meanwhile keeps that player's held buttons down and fades out the stick and axis values.
  - A component's `TickEvents.PrePhysics` and `TickEvents.PostPhysics`. A predicted tick handler runs on a client every frame, at that client's frame rate.
- Epic's guide gives two rules for the handlers. Input events and tick events fire at different rates, so an input handler stores the input in `<predicts>` fields for the tick handler to apply. Tick handlers can run in a different order on a client than on the server, so the guide recommends reading every position before writing any, or having one handler update the entities that interact, in a fixed order.

## `<predicts>` fields and `struct<predicts>`

- Predicted code reads and `set`s a field only when the field is marked, whether the field is a `var` or not: `var Health<predicts>:int = 100`. An access to an unmarked field is a compile error that names the `dictates` effect. Epic's guide says that the server syncs these fields to each client in range: the `<predicts>` fields of the object whose `<predicts>` method is subscribed and of every object reachable from it through `<predicts>` fields.
- A `<predicts>` field holds an `int`, a `float`, a `logic`, an enum value, a reference to a class instance, an option of one of those, or a `struct<predicts>` value. The compiler rejects these types as not supported yet: a string, an array, a map, and a `subtype`. Epic's guide says that none of the four works inside an option or a marked struct field. A class takes the specifier only on its fields and its methods (above), so through the reference predicted code reaches the instance's `<predicts>` fields and `<predicts>` methods and nothing else.
- A struct takes `<predicts>` on its declaration so that predicted code can construct it, as in `drive_state := struct<predicts>:`. It also takes `<predicts>` on each field that predicted code accesses, as in `Throttle<predicts>:float = 0.0`. A parametric struct cannot be `<predicts>`.
- An `<override>` of a `<predicts>` field is `<predicts>` already, and repeating the specifier on the override is an error.
- Locals, parameters, and module-scope constants work in predicted code without the specifier. `<predicts>` on a local is an error. A module-scope `var` is accessed only inside `dictate`.
- An `@editable` field takes the specifier too: `@editable Speed<predicts>:float = 800.0`.

## `dictate`

- `dictate:` opens a block that runs on the server alone, inside a `<predicts>` function: a client skips the block. The one-line form is `dictate { ... }`. Epic's guide says that the block has the type `void`.
- The limits of predicted code end at the block. Rewards, damage, eliminations, and device calls therefore go there.
- Epic's guide warns against a `dictate` block that changes what the predicted code following the block computes, as a `set` on a local `var` does: the client and the server then compute different results.

## What predicted code can call

- Besides the creator's own `<predicts>` functions, predicted code calls the API declarations that the digests mark with `<predicts>`. The mark is per overload, and the marked declarations include these:
  - Entity and component queries: `GetComponent[]`, `GetComponents()`, `FindDescendantComponents()`, `FindAncestorComponents()`, `IsInScene[]`, and a component's `Entity`.
  - `GetGlobalTransform()` and `SetGlobalTransform()` of an entity (below).
  - `Play()` and `Stop()` of `sound_component` and of `particle_system_component`.
  - Math functions of `/Verse.org/Verse`, such as `Clamp`, `Min`, and `Lerp`.
  - These types of `/Verse.org/SpatialMath` with their functions and operators: `vector3`, `rotation`, and `transform`. `ToString()` of a `rotation` or of a `transform` is not marked.
  - `ToString()` of an `int`, a `float`, a `char`, or a string.
  - `Join()` of strings, `Err()`, `Print()` of a string or a `message`, and a `log` instance's `Print()` of a string.
- Every other API call goes inside `dictate`. Among them are the functions of every built-in device, hierarchy changes such as `RemoveFromParent()`, `GetLocalTransform()` and `SetLocalTransform()`, and `Enable()` and `Disable()` of a `mesh_component`.
- Epic's guide says that cameras cannot be predicted yet.
- Epic's API reference pages do not show `<predicts>` reliably, so take the effect from the digests.

## Entity transforms in predicted code

- Epic's guide gives these rules for `GetGlobalTransform()` and `SetGlobalTransform()` in predicted code:
  - Read and write: an ordinary Scene Graph entity.
  - Read only: the root entity of a Fortnite character, and an entity whose transform follows another entity as its origin.
  - No access: an entity with a simulating `keyframed_movement_component`, an entity backed by a device or by a Fortnite actor other than a character, a part of a Fortnite character other than its root entity, and an entity that follows an origin other than an entity. A `keyframed_movement_component` that is paused or stopped still blocks the access.
- Epic's guide says that a disallowed access raises a runtime error on the client and ends the call at that line, and that an access to an entity that has not synced to the client, such as one out of range, ends the call there with no error. In both cases, the guide says, the server runs the method to its end, so the method can look as if it were not predicted. The guide recommends an `IsInScene[]` check before predicted code uses a stored entity reference.
- Epic's guide says that the engine blends a small difference between the predicted transform and the server's, and jumps to the server's transform when the difference is very large.

## When prediction turns off

- Epic's guide says that prediction is off for the whole island while the island setting Enable Physics (Beta) is on.
- Epic's guide says that the engine ends a single predicted call that runs too long, loops too often, or nests calls too deeply. It says that prediction turns off for a player who keeps hitting those limits or whose connection cannot keep up with the updates, and that the player's client then waits for the server again. In a session launched from UEFN, the guide says, a player who keeps hitting the limits gets a warning on screen in place of losing prediction, and the engine only logs a warning for a connection that cannot keep up. The guide also says that a runtime error in predicted code ends only its own call on the client and does not turn prediction off.
- The client's network stats overlay shows whether prediction is on or was turned off automatically.
- Epic's guide says that predicted code has no time cap per frame, so a heavy handler lowers the frame rate of the player whose client runs it.

## Gotchas

- The Book of Verse's Effects chapter still says that the `<predicts>` effect is not yet released. That note is out of date.
- A `<predicts>` method can be subscribed to an event that is not supported, such as a device's event, and the subscription compiles. Epic's guide says that device events and mesh overlap events fire on the server alone, so the method is not predicted. For an area that must react at once when a player reaches it, the guide recommends a distance check in a predicted tick handler.
- The compiler's message for a forbidden call or construction in predicted code can name the wrong effect: it reads "has the 'transacts' effect, which is not allowed by its context". The cause is the callee's `dictates` effect. The fix is `<predicts>` on the callee or a `dictate` block around the call, never a heap specifier.
