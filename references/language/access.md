# Access: visibility levels, scoped access, split read and write access, annotations, localization and `<localizes>`

## Visibility levels

| Specifier | Visible to |
|---|---|
| `<public>` | Everyone who can reach the containing module or type. |
| `<internal>` | The defining module and the modules nested inside it. The default when nothing is written, except for the fields of a struct, which are public (structs-enums.md). |
| `<protected>` | The defining class and its subclasses. |
| `<private>` | The immediately enclosing scope (the class). Not allowed on struct fields. |
| `<scoped{ModA, ModB}>` | Code inside the listed modules and inside the defining module. |
| `<epic_internal>` | On a definition's name: Epic-authored code only. On `class`, as in `class<epic_internal>`: creators cannot construct or subclass the class, and the specifier on the class's name decides who sees the class. |

- Access specifiers apply to modules, classes, interfaces, structs, enums, type aliases, functions, methods, fields, and module-scope constants.
- A definition's name takes at most one access specifier (`<scoped{A}><scoped{B}>` is an error). An override takes no access specifier of its own and inherits the access specifier of the member that it overrides.
- An access specifier on `class`, `struct`, or `interface` governs construction, as in `thing<public> := class<internal>{}`: only code with that access can construct an instance, declare a subclass, or implement the interface. The specifier on the name still decides who sees the type, so code without that access can still name the type in a signature and use an instance that it receives. A `<public>` constructor function of the class lets such code construct an instance.

## Scoped access

- A scoped specifier can be given a name and reused: `Shared<public> := scoped{ModuleA, ModuleB}` defines `Shared`, and `shared_resource<Shared> := class:` uses `Shared` as its access specifier.
- A scoped specifier grants access only to the definition it marks; every intermediate module on the path must also be visible.

## Split read and write access

`var<protected> Score<public>:int = 0`: the specifier on `var` governs writes, and the specifier on the name governs reads. The write level must be at least as restrictive as the read level. A typical use is `var<private> Count<public>:int = 0`, a field that code outside its class can read but cannot write.

## Annotations `@name`

- `@ignore_unreachable` on a `case` arm suppresses the error for a duplicate pattern and the warning for an unreachable `_` arm (control-flow.md).
- UEFN adds its own annotations, like `@editable`, which exposes a field to the editor.

## Localization `<localizes>`

- `WelcomeMessage<localizes>:message = "Welcome!"`. The type annotation `:message` is mandatory and the right side must be a string literal (an error for `"A" + "B"`).
- Parameterized: `GreetPlayer<localizes>(PlayerName:string):message = "Hello, {PlayerName}!"`; named parameters and destructured tuple parameters work; named parameters may have defaults. Parameters may be `string`, `int`, `float`, `message`, or `agent` and its subtypes. A parameter of type `int` is rendered with thousands separators, as in `190,091`. A parameter of type `float` is rendered with thousands separators and at most three decimal places, without trailing zeros: `1234567.891` as `1,234,567.891`, `3.0` as `3`, and `0.000123` as `0`. `ToString` formats a `float` differently (primitives.md). A parameter of type `message` is rendered as that message's text. A parameter of type `agent` is rendered as the player's name in a text widget, while `Localize()` renders it as an empty string. Option types (`Player:?string`) and classes defined in a project are rejected, and so is every other type, such as `logic` and Epic's other classes.
- Braces in the literal hold a parameter name or a code point (`{0u004d}`), and whitespace and comments are allowed inside the braces. An identifier in braces that is not a parameter is not interpolated: the rendered text shows the identifier with its braces, as `{GlobalName}`. Any other expression in braces is an error. Literal braces are written `\{ \}`. When `Name` is a parameter, `\{Name\}` is still interpolated.
- `<localizes>` definitions live at module or file scope or as class fields, never inside a function body. The literal is what gets translated; runtime values passed as parameters are not translated automatically. Access specifiers apply to `<localizes>` definitions. A subclass may override a `<localizes>` field. An `<abstract>` class may declare a `<localizes>` field without a value.
- `Localize(Msg):string` renders a `message` to a `string`. UI widgets accept a `message` directly.
- `Join(Messages, Separator)` builds one `message` from an array of `message` values, with a `message` as the separator.

## Gotchas
