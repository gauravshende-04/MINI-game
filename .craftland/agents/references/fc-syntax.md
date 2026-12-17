# FC Syntax Reference

This is an agent-facing syntax reference derived from `FCGLexer.g4` and `FCGParser.g4`, with control-flow and numeric-literal notes checked against the compiler implementation.

Use this file only for FC grammar and common syntax forms. For APIs, types, events, enums, components, generated project symbols, imports, and package symbols, use `fc-symbol-lookup`. For assetIds, entityIds, UI objects, script attachments, button bindings, and current editor state, use `fc-asset-check`.

## File Forms

`.fcg` graph files:

```fcg
import "StdLibrary.fcc" as StdLib
import OtherScript as Other from "./OtherScript.fcg"

graph MyGraph {
    count int

    func Start() {
    }
}
```

`.fcc` header files contain imports followed by declarations:

```fcg
import "StdLibrary.fcc" as StdLib

define MyType: int
event MyEvent(value int)
func Helper(value int) int
```

## Imports

Library import:

```fcg
import "StdLibrary.fcc" as StdLib
```

Script reference import (`as Alias` is optional):

```fcg
import ScriptName as Alias from "./ScriptName.fcg"
import ScriptName from "./ScriptName.fcg"
```

## Header Declarations

Type definition:

```fcg
define Health: int
```

Function point type:

```fcg
define Callback: func(player entity<Player>)
```

Alias:

```fcg
alias NumberLike = int | float
alias EntityAndTransform = entity<Player> & Transform
```

Enum:

```fcg
enum Team {
    Red = 1
    Blue = 2
}
```

Tuple:

```fcg
tuple SpawnInfo {
    position Vector3
    yaw float
}
```

Component:

```fcg
component CustomState {
    hp int
    name string
}
```

Event declaration:

```fcg
event PlayerScored(player entity<Player>, score int)
```

Function declaration:

```fcg
func ClampScore(score int) int
```

Declare graph:

```fcg
declare graph EnemyAI {
    target entity<Player>
    func Reset()
}
```

## Decorators

Decorator forms:

```fcg
[readonly]
speed float

[accept entity<Player>]
define PlayerEntity: entity<Player>

[element int]
enum ScoreType {
    Normal = 1
}

[bridging]
component BridgeComponent {
}

[combine Transform, Player]
component PlayerView {
}
```

Custom decorators use bracketed identifiers:

```fcg
[platform_client]
graph ClientGraph {
}
```

## Graph Body

Graph declaration:

```fcg
graph MyGraph {
    score int
    enabled bool = true

    func Start() {
    }

    event Game.Start() {
    }
}
```

Graph members are properties, functions, or event listeners.

Property forms:

```fcg
score int
name string = "player"
team = Team.Red
```

## Function Signatures

Function syntax uses `name Type` parameters and return type after the parameter list:

```fcg
func Add(a int, b int) int {
    return a + b
}
```

Async function:

```fcg
async func LoadData(player entity<Player>) {
}
```

Out parameter:

```fcg
func TryGetScore(out var score int) bool {
    return true
}
```

Anonymous function:

```fcg
var callback = func(player entity<Player>) {
}
```

## Statements

Local variable:

```fcg
var count int
var name string = "abc"
var pos = Vector3{0, 0, 0}
```

Assignment and self modification:

```fcg
count = 1
count += 2
count++
count--
```

Function call:

```fcg
DoSomething(player)
```

Async call:

```fcg
start DoSomething(player)
wait DoSomething(player)
```

Out argument:

```fcg
TryGetScore(out var score)
```

If / else:

```fcg
if count > 0 {
    score += count
} else if count == 0 {
    score = 0
} else {
    score = -1
}
```

Switch / case:

```fcg
func SelectReward(tier int) int {
    switch tier {
        case 1:
        case 2:
            return 10
        case 3:
            return 20
        default:
            return 0
    }
}
```

- Use `switch expression { case expression: statements }`. Parentheses around the selector are optional. A selector is required; conditionless `switch { ... }` is not supported.
- The selector is evaluated once. Case labels may be expressions, including calls returning a value; comparisons follow ordinary `==` rules and are tested in source order.
- Only the first matching branch group runs. There is no fallthrough and no implicit execution of later branch bodies. Do not add `break` to end a switch branch.
- Stack empty labels, as `case 1:` followed by `case 2:`, to share a body. Comma-separated labels such as `case 1, 2:` are not supported.
- `default:` is optional, may appear at most once, and must be the last label.
- Each branch body has its own local scope; its local variables are not available after the switch or in other branch bodies.
- `switch` is not a `break` / `continue` target. These statements still target the nearest enclosing loop; using them in a switch without an enclosing loop is an error.

Index for loop:

```fcg
for i = 0, count, 1 {
}
```

Range for loop:

```fcg
for i, item in items {
}
```

While:

```fcg
while count > 0 {
    count--
}
```

Return / break / continue (`break` and `continue` require an enclosing loop):

```fcg
return value
break
continue
```

## Expressions

Cast:

```fcg
value as int
```

Call expression:

```fcg
Math.Min(a, b)
```

Generic or component access:

```fcg
thisEntity<Transform>.Position
player<Player>.Name
```

Field access:

```fcg
position.X
```

Index access:

```fcg
items[i]
```

Type expression:

```fcg
typeof(entity<Player>)
```

Operators supported by grammar:

```fcg
!flag
~mask
-value
a * b / c % d
a + b - c
a << b
a >> b
a & b
a ^ b
a | b
a == b
a != b
a < b
a <= b
a > b
a >= b
a && b
a || b
```

## Types

Primitive and built-in types:

```fcg
object
bool
int
int64
float
BigFloat
string
Vector2
Vector3
Quaternion
LocString
```

Generic types:

```fcg
entity<Player>
List<int>
Map<string, int>
List<entity<Player>>
```

Namespaced type:

```fcg
StdLib.SomeType
```

Function point type:

```fcg
func(player entity<Player>) bool
```

### BigFloat

`BigFloat` is the case-sensitive type declared in `StdLibrary.fcc`, not a separate numeric-literal token or a lowercase `bigfloat` keyword. Import the standard library before using it. It represents a decimal mantissa multiplied by a power of ten. Native literal parsing retains up to 18 significant decimal digits with rounding; the normalized exponent must fit a signed 32-bit integer.

Inside a function:

```fcg
var amount BigFloat = 1.25e100
var tiny BigFloat = -3.14e-20
var precise BigFloat = 16777217.5
var grouped BigFloat = (+1_000.25)
var doubled = amount * 2
amount += 1
var values = List<BigFloat>{1e100, amount}
var byId = Map<int, BigFloat>{1: 1e100}
```

- The expected type controls native literal parsing: explicit `BigFloat` variables, graph properties, parameters, return types, and typed collection elements accept decimal integer, decimal fraction, and scientific-notation literals directly.
- Keep an explicit `BigFloat` context for large constants. `var value = 1e100` does not infer `BigFloat`; it follows ordinary numeric-literal parsing.
- A `BigFloat` destination does not automatically make every operand of a compound expression a `BigFloat`. Declare large operands as `BigFloat` before combining them.
- Native literals support signs, parentheses, and digit separators such as `_`. Hexadecimal, binary, octal, leading-zero integers such as `010` / `00`, and suffixes such as `1K` are not native `BigFloat` literals.
- `+`, `-`, `*`, and `/` between a `BigFloat` and `BigFloat` / `int` / `float` / `Number` produce a `BigFloat`. Unary `+` / `-`, `+=`, `-=`, `*=`, `/=`, `++`, and `--` are supported. Remainder, bitwise operations, direct arithmetic with an `int64` operand, and vector arithmetic with `BigFloat` are not supported.
- Scalar `int`, `int64`, and `float` values can be assigned to `BigFloat`. This does not enable direct `int64` arithmetic or implicit narrowing from `BigFloat` to `int` / `float`.
- Typed collection literals can contain native `BigFloat` constants. An existing `List<int>` cannot be assigned wholesale to `List<BigFloat>`; container elements are not implicitly converted.

## Literals

Basic literals:

```fcg
nil
true
false
123
0xFF
1.5
"text"
`raw text`
#FF00FF
```

Vector literals:

```fcg
Vector2{1, 2}
Vector3{1, 2, 3}
Quaternion{0, 0, 0, 1}
```

List literal:

```fcg
List<int>{1, 2, 3}
```

Map literal:

```fcg
Map<string, int>{"a": 1, "b": 2}
```

Tuple literal:

```fcg
SpawnInfo{position = Vector3{0, 0, 0}, yaw = 0}
```

LocString literal:

```fcg
LocString{"key.name", List<object>{playerName}}
```

## Common Wrong Patterns

Do not use TypeScript or C# parameter syntax:

```fcg
// Wrong
func Move(player: entity<Player>) {
}

// Correct
func Move(player entity<Player>) {
}
```

Do not put the return type before the function name:

```fcg
// Wrong
int GetCount() {
    return 1
}

// Correct
func GetCount() int {
    return 1
}
```

Do not write graph fields as local variables:

```fcg
// Wrong
var score int

// Correct
score int
```

Do not use constructor-call syntax for vectors:

```fcg
// Wrong
Vector3(1, 2, 3)

// Correct
Vector3{1, 2, 3}
```

Do not call async syntax after the function name:

```fcg
// Wrong
DoSomething(player).wait()

// Correct
wait DoSomething(player)
```

Do not put platform decorators on graph-body event listeners. For client-only or server-only event handling, put the platform decorator on the graph:

```fcg
// Wrong
graph ClientGraph {
    [platform_client]
    event UI.ButtonClicked(button entity<UIWidgetButton>, player entity<Player>) {
    }
}

// Correct
[platform_client]
graph ClientGraph {
    event UI.ButtonClicked(button entity<UIWidgetButton>, player entity<Player>) {
    }
}
```

Do not use package cache paths as imports:

```fcg
// Wrong
import "Temp/UGCLanguage/packages/libId/Some.fcc" as Some

// Correct
import "Some.fcc" as Some
```
