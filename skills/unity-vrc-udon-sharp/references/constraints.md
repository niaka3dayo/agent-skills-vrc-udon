# UdonSharp Constraints Reference

Complete reference of C# features and their availability in UdonSharp, including SDK version availability,
compiler behavior details, and annotated code examples.

SDK version labels in this reference mark when a feature was introduced. The active target and the support policy are in [SKILL.md](../SKILL.md#sdk-versions).

> For the quick-reference checklist and code generation rules, see `rules/udonsharp-constraints.md`.

---

## Table of Contents

- [Compiler Behavior Overview](#compiler-behavior-overview)
- [Supported Features](#supported-features)
- [Features Unsupported in Udon Runtime](#features-unsupported-in-udon-runtime)
- [Behavioral Differences from Standard C](#behavioral-differences-from-standard-c)
- [GetComponent and SDK Version Notes](#getcomponent-and-sdk-version-notes)
- [uGUI Button Event Registration](#ugui-button-event-registration)
- [Unity Callback Override Rules](#unity-callback-override-rules)
- [VRChat-Specific Types](#vrchat-specific-types)
- [Known Limitations and Caveats](#known-limitations-and-caveats)
- [Quick Validation Checklist](#quick-validation-checklist)
- [Advanced Constraint Workarounds](#advanced-constraint-workarounds)
- [See Also](#see-also)

## Compiler Behavior Overview

UdonSharp transpiles C# source to Udon Assembly, which runs on VRChat's UdonVM. Editor-side conversion and Udon runtime execution are distinct contexts. This has several implications:

- **Static analysis for Udon runtime code**: Features blocked by the Udon compiler cause compile errors, not runtime exceptions.
- **Field initializers are Editor-evaluated C#**: Their expressions generate initial data for the compiled Udon program rather than UdonVM instructions. Some ordinary C# features that are blocked in Udon runtime code are valid in this limited context.
- **Struct semantics differ**: UdonVM passes structs by value; mutating methods on structs return new values and do not modify the original.
- **Method lookup cost**: UdonVM performs string-based method lookup; public methods are visible to Udon's event system and incur slightly higher overhead.
- **`int` arithmetic wraps; narrowing integer conversions are checked**: `int` `+`, `-`, `*`, and `++` wrap like unchecked C#, but converting a value that does not fit into a smaller integer type throws `OverflowException` and halts the behaviour, for example `(int)` of a `long` above `int.MaxValue`, or `++` on a `byte` at 255. See [Numeric Overflow](#numeric-overflow-wrapping-arithmetic-checked-casts).
- **No JIT**: There is no just-in-time compilation. All method dispatch is interpreted.

### Inspector visibility vs. Unity serialization

`[HideInInspector]` hides a public field from the Inspector but does not disable Unity serialization. Use `[HideInInspector] public` when Editor-time wiring produces a value that must be persisted into a Scene or Prefab. Use `[System.NonSerialized] public` when another UdonBehaviour needs runtime-only access through direct access or `SetProgramVariable`; these values should be assigned by runtime code rather than loaded from the Scene/Prefab.

```csharp
// Positive example: editor-time wiring is intentionally persisted.
[HideInInspector] public GameObject bakedTarget; // Editor-time wiring; value must be persisted into a Scene or Prefab.

// Runtime-only example: another behaviour fills this value before a callback.
[System.NonSerialized] public int selectedIndex = -1;
```

If `[HideInInspector]` is intentional, comment the persistence reason next to the declaration. Do not use it as a substitute for `[System.NonSerialized]` on temporary runtime state.

---

## Supported Features

### Data Types

| Type | Status | SDK Added | Notes |
|------|--------|-----------|-------|
| `int`, `float`, `double`, `bool` | Supported | 3.0+ | Basic value types work normally |
| `string`, `char` | Supported | 3.0+ | String interpolation (`$""`) available |
| `Vector3`, `Quaternion`, `Color` | Supported | 3.0+ | Unity struct types; see struct mutation caveat |
| `GameObject`, `Transform` | Supported | 3.0+ | Unity object types |
| `T[]` (one-dimensional arrays) | Supported | 3.0+ | Primary collection type (see note below for `UdonBehaviour[]` in Udon Graph) |
| `T[,]` (multi-dimensional arrays) | Blocked | — | Use jagged arrays `T[][]` instead |
| `T[][]` (jagged arrays) | Supported | 3.0+ | Arrays of arrays |

> **Verified (SDK 3.10.6):** `UdonBehaviour[]` fields work in UdonSharp, but the type cannot be added as a variable in **Udon Graph**: adding one immediately raises an assembly error (`TypeResolverException: Type referenced by 'VRCUdonUdonBehaviourArray' could not be resolved.`). In Graph programs, keep behaviour references in UdonSharp instead, or store them in a different container type.

### Control Flow

| Feature | Status | SDK Added | Notes |
|---------|--------|-----------|-------|
| `if`/`else` | Supported | 3.0+ | |
| `switch` | Supported | 3.0+ | |
| `for`, `foreach` | Supported | 3.0+ | |
| `while`, `do-while` | Supported | 3.0+ | |
| `break`, `continue`, `return` | Supported | 3.0+ | |
| Ternary operator `? :` | Supported | 3.0+ | |
| Null-coalescing `??` | Supported | 3.0+ | |
| Null-conditional `?.` | Supported | 3.0+ | |

### Methods and Properties

| Feature | Status | SDK Added | Notes |
|---------|--------|-----------|-------|
| User-defined methods | Supported | 3.0+ | Parameters and return values work |
| `out`/`ref` parameters | Supported | 3.0+ | See [Extern Calls with out/ref Arguments](#extern-calls-with-outref-arguments) for extern call caveat |
| `params` keyword | Supported | 3.0+ | Variable arguments |
| Extension methods | Supported | 1.0+ | Works in UdonSharp 1.0+; static methods also valid |
| Properties (get/set) | Supported | 3.0+ | |
| Virtual methods | Supported | 3.0+ | For inheritance; keep cross-behaviour virtual methods `public` (see [Object-Oriented Features](#object-oriented-features)) |
| `[RecursiveMethod]` | Required | 3.0+ | Attribute required for recursive calls |

### Object-Oriented Features

| Feature | Status | SDK Added | Notes |
|---------|--------|-----------|-------|
| `UdonSharpBehaviour` inheritance | Supported | 3.0+ | Required base class |
| Single inheritance | Supported | 3.0+ | One base class only |
| UdonSharpBehaviour-to-UdonSharpBehaviour inheritance | Supported | 3.0+ | Can inherit from custom UdonSharpBehaviours |
| Abstract classes | Supported | 3.0+ | |
| Virtual methods | Supported | 3.0+ | For polymorphism; keep cross-behaviour virtual methods `public` (see note below) |
| Static methods | Supported | — | Added in UdonSharp 1.0. On an `UdonSharpBehaviour` or on a plain `static` class; `const` fields also work. Static fields are blocked (see Language Features below) |
| Partial classes | Supported | 3.0+ | Split class across files |
| `typeof()` | Supported | 3.0+ | |

> **Verified (SDK 3.10.6):** `public virtual` / `public override` dispatch through a base-class reference works, including across behaviours. But a **non-`public`** (`internal`, `protected`, `protected internal`) virtual method that is overridden in a derived class and then called **from another behaviour through a base-class reference** fails silently — no exception, no log — and returns a default or stale value instead of either implementation's result. Keep cross-behaviour virtual methods `public`, and do not rely on non-`public` virtual dispatch across behaviour boundaries.

---

## Features Unsupported in Udon Runtime

### Collections and Generics

| Feature | Status | SDK Added | Alternative |
|---------|--------|-----------|-------------|
| `List<T>` | Blocked in Udon runtime | — | Use `T[]` arrays or `DataList` (SDK 3.7.1+); Editor-evaluated initializers may use it to generate a final Udon-supported value |
| `Dictionary<T,K>` | Blocked in Udon runtime | — | Use `DataDictionary` from VRC SDK (SDK 3.7.1+); same initializer boundary as `List<T>` |
| `Queue<T>`, `Stack<T>` | Blocked in Udon runtime | — | Implement with arrays |
| `HashSet<T>` | Blocked in Udon runtime | — | Use arrays with manual deduplication |
| Generic type parameters | Blocked in Udon runtime | — | Use concrete types |

**DataList / DataDictionary (SDK 3.7.1+):**

> **When to use:** Prefer fixed-size `T[]` arrays for most cases — they are faster, type-safe at compile time, and work with `[UdonSynced]`. Use `DataList` / `DataDictionary` only when: (1) the collection size is truly unknown at compile time and varies at runtime, (2) you need heterogeneous value types in a single container (via `DataToken`), or (3) you are parsing JSON with `VRCJson` (which returns `DataDictionary` / `DataList` natively). Do not adopt DataList just because it feels more familiar than manual array resizing — the `ArrayUtils` helper pattern (see [patterns-utilities.md](patterns-utilities.md)) covers `Add` / `Remove` / `FindIndex` for typed arrays with no boxing overhead.

```csharp
using VRC.SDK3.Data;

// Instead of List<string>
DataList stringList = new DataList();
stringList.Add("item1");
stringList.Add("item2");
string first = stringList[0].String;
int count = stringList.Count;

// Iterate a DataList
for (int i = 0; i < stringList.Count; i++)
{
    Debug.Log(stringList[i].String);
}

// Instead of Dictionary<string, int>
DataDictionary dict = new DataDictionary();
dict["key1"] = 100;
dict["key2"] = 200;
int value = dict["key1"].Int;

// Check key existence
if (dict.ContainsKey("key1"))
{
    Debug.Log("Found: " + dict["key1"].Int);
}
```

### Language Features

| Feature | Status | SDK Added | Alternative |
|---------|--------|-----------|-------------|
| `interface` | Blocked | — | Use base class or `SendCustomEvent` |
| Method overloading | Supported for direct calls | — | Keep `[NetworkCallable]` method names unique; see below |
| Operator overloading | Blocked | — | Use explicit methods |
| `try`/`catch`/`finally` | Blocked | — | Use defensive null checks |
| `throw` exceptions | Blocked | — | Use return values for errors |
| `async`/`await` | Blocked | — | Use `SendCustomEventDelayedSeconds` |
| `yield return` (coroutines) | Blocked | — | Use delayed events |
| Delegates | Blocked | — | Use `SendCustomEvent` |
| `Button.onClick.AddListener()` | Blocked | — | Inspector OnClick -> `SendCustomEvent` |
| Events (C# events) | Blocked | — | Use UdonSharp events |
| LINQ | Blocked in Udon runtime | — | Use manual loops; Editor-evaluated initializers may use it to generate a final Udon-supported value |
| Anonymous types | Blocked | — | Define explicit types |
| Lambda expressions | Blocked in Udon runtime | — | Use named methods; Editor-evaluated initializers may use them during initial value generation |
| Local functions | Blocked | — | Use private methods |
| Static fields (non-`const`, including `static readonly` and static auto-properties) | Blocked | — | Use instance fields, pass the value as a parameter, or use `const`; see below |
| Pattern matching | Blocked | — | Use traditional `if`/`switch` |

**Static Members:**

A non-`const` `static` field is valid C#, so Unity's script compilation passes, and the UdonSharp
compiler then rejects it with `Static fields are not yet supported on user defined types`. The
error appears only in the UdonSharp compiler output.

`static` methods are supported and hold no state: put shared stateless logic in them and pass
values in as parameters. They can be declared on an `UdonSharpBehaviour` or on a plain `static`
class that does not inherit from it, and another behaviour can call them.

Verified on SDK 3.10.6 (UdonSharp compile and a one-player ClientSim run): a static method on the
same behaviour, on another behaviour, and on a plain static class, a `const` on that class, and
the compile error for a `private static int` field. A `private static readonly int` field fails
with the same error, and so does a static auto-property (`public static int Counter { get; set; }`),
whose compiler-generated backing field is reported at `(1,1)` with no file name. A static property
with no backing field (`public static int Answer => 42;`) compiles. Not checked: running a static
property, and the live client.

**Method Overloading and Event Entry Points:**

Ordinary UdonSharp methods can share a name when their parameter types or counts
differ. Direct calls resolve the matching signature, including methods with return
values. This is verified in SDK 3.10.5; it is not a feature introduced in that SDK.

```csharp
public void _DoSomething(int value) { Debug.Log(value); }
public void _DoSomething(string value) { Debug.Log(value); }

public void _RunExample()
{
    _DoSomething(42);
    _DoSomething("hello");
}
```

Event dispatch has separate constraints:

- `SendCustomEvent(string)` takes an event name, not arguments or a signature.
  Use a `public`, parameterless entry point that calls the desired overload.
  That string call cannot select an overload that accepts arguments. A parameterless
  entry point with the same name can coexist with ordinary overloads.
  For local-only entry points, prefix the name with `_` and omit `[NetworkCallable]`.
  Parameterless public methods without `_` can also be reached by legacy
  `SendCustomNetworkEvent` calls. For network entries, validate
  `NetworkCalling.CallingPlayer` and apply the world's authorization policy;
  see [Network Event Hardening](networking.md#network-event-hardening-and-sender-authorization).
- A `[NetworkCallable]` method must not share its name with another method,
  even if the other method lacks the attribute. Use distinct names for network
  entry points; see [NetworkCallable constraints](networking.md#networkcallable-constraints).
- Built-in Unity/Udon callbacks must keep their supported signatures. Ordinary
  overload support does not allow arbitrary overloads of built-in events.

The SDK 3.10.5 compiler implements these distinctions in
`Packages/com.vrchat.worlds/Integrations/UdonSharp/Editor/Compiler/CompilationContext.cs`
(`BuildMethodLayout`). Source: [SDK 3.10.5 release](https://github.com/vrchat/packages/releases/tag/3.10.5)
and [official network-event requirements](https://creators.vrchat.com/worlds/udon/networking/events/).

**Exception Handling Alternative (defensive programming):**

```csharp
// WRONG - try/catch not supported
try {
    ProcessData(data);
} catch (Exception e) {
    Debug.LogError(e.Message);
}

// CORRECT - guard clauses and early returns
if (data == null)
{
    Debug.LogError("[MyScript] Data is null, aborting ProcessData");
    return;
}
ProcessData(data);
```

**Async / Coroutine Alternative:**

```csharp
// WRONG - async/await and coroutines not supported
private async Task DelayedAction()
{
    await Task.Delay(2000);
    _DoSomething();
}

// CORRECT - use SendCustomEventDelayedSeconds
public void _TriggerDelayed()
{
    SendCustomEventDelayedSeconds(nameof(_DoSomething), 2f);
}

public void _DoSomething()
{
    // Called 2 seconds later
}
```

### System Namespaces

| Namespace | Status | SDK Added | Notes |
|-----------|--------|-----------|-------|
| `System.IO` | Blocked | — | Not available (security restriction) |
| `System.Net` | Blocked | — | Use `VRCStringDownloader`, `VRCImageDownloader` |
| `System.Reflection` | Blocked | — | Not available |
| `System.Threading` | Blocked | — | Not available |
| `System.Linq` | Blocked in Udon runtime | — | Use manual loops; Editor-evaluated initializers are the limited exception described below |
| `System.Text.StringBuilder` | Available | **3.7.1** | Efficient string concatenation |
| `System.Text.RegularExpressions` | Available | **3.7.1** | Pattern matching (Regex) |
| `System.Random` | Available | **3.7.1** | Deterministic random with seed |
| `System.Type` | Available | **3.7.1** | Runtime type interaction |

**StringBuilder (SDK 3.7.1+):**

```csharp
using System.Text;

public class StringBuilderExample : UdonSharpBehaviour
{
    public void _BuildPlayerList()
    {
        VRCPlayerApi[] players = new VRCPlayerApi[VRCPlayerApi.GetPlayerCount()];
        VRCPlayerApi.GetPlayers(players);

        StringBuilder sb = new StringBuilder();
        sb.Append("Players:\n");

        foreach (VRCPlayerApi player in players)
        {
            if (player != null && player.IsValid())
            {
                sb.Append("- ");
                sb.Append(player.displayName);
                sb.Append("\n");
            }
        }

        Debug.Log(sb.ToString());
    }
}
```

**Regex (SDK 3.7.1+):**

```csharp
using System.Text.RegularExpressions;

public class RegexExample : UdonSharpBehaviour
{
    public bool IsValidUsername(string username)
    {
        // 3-16 characters, alphanumeric and underscores only
        Regex pattern = new Regex(@"^[a-zA-Z0-9_]{3,16}$");
        return pattern.IsMatch(username);
    }
}
```

**System.Random with seed (SDK 3.7.1+):**

```csharp
public class SeededRandom : UdonSharpBehaviour
{
    private System.Random _rng;

    void Start()
    {
        // Seed with player count for deterministic-per-session results
        _rng = new System.Random(VRCPlayerApi.GetPlayerCount());
    }

    public int NextInt(int minInclusive, int maxExclusive)
    {
        return _rng.Next(minInclusive, maxExclusive);
    }
}
```

### Unsafe and Low-Level Features

| Feature | Status | SDK Added | Notes |
|---------|--------|-----------|-------|
| `unsafe` keyword | Blocked | — | Memory safety restriction |
| Pointers (`*`, `&`) | Blocked | — | Not available |
| `fixed` statement | Blocked | — | Not available |
| `stackalloc` | Blocked | — | Not available |

---

## Behavioral Differences from Standard C#

### Numeric Overflow (Wrapping Arithmetic, Checked Casts)

`int` arithmetic wraps as in unchecked C#. Conversions to a smaller integer type do not: a value that does not fit throws `OverflowException`, and the UdonBehaviour halts. This includes `++` on a `byte`, because the result is converted back to `byte`. A `double` to `float` conversion does not throw; an out-of-range value becomes infinity. Verified in the Udon VM (SDK 3.10.6):

```csharp
int max = int.MaxValue;
int sum = max + 1;        // int.MinValue: wraps, no exception (++ and * wrap too)

long big = 3000000000L;
int narrowed = (int)big;  // throws OverflowException; the behaviour halts

byte counter = 255;
counter++;                // throws OverflowException; an int would wrap

float f = (float)double.MaxValue;  // float.PositiveInfinity, no exception

// Range-check before a narrowing cast
if (big >= int.MinValue && big <= int.MaxValue)
{
    narrowed = (int)big;
}

// A counter that must not wrap needs its own guard
if (value < int.MaxValue)
{
    value++;
}
```

Code that depends on `int` wrapping, such as the difference between two `GetServerTimeInMilliseconds()` values, works as written while the real gap is under about 24.8 days (see [networking.md](networking.md#server-time-wraps-and-can-be-negative)).

### Struct Method Mutation

UdonVM passes structs by value. Methods that appear to mutate a struct (like `Normalize()`) actually return a new value and leave the original unchanged:

```csharp
// WRONG - Normalize() doesn't change v
Vector3 v = new Vector3(3, 4, 0);
v.Normalize();
Debug.Log(v); // Still (3, 4, 0)!

// CORRECT - use the property form, which returns a new value
Vector3 v = new Vector3(3, 4, 0);
v = v.normalized;
Debug.Log(v); // (0.6, 0.8, 0)

// Same applies to other struct mutating patterns:
Quaternion q = transform.rotation;
q.Normalize();           // WRONG - q is not normalized
q = q.normalized;        // CORRECT
```

### Editor-Evaluated Field Initializers vs. Udon Runtime

UdonSharp evaluates field initializer expressions as ordinary C# on the Unity/Editor side. It stores the resulting value as initial data for the compiled Udon program; the initializer expression itself does not execute in Udon runtime. This allows ordinary C# features such as LINQ, lambdas, and `List<T>` to generate a final value that Udon can hold. A `Random.Range` call in an initializer is evaluated in the Editor and stored as a baked default, not runtime randomness.

Use `Start()` or a lazy-init guard only for local or per-client randomness. For shared per-object or per-session seed/state, the owner generates it and stores it in a `[UdonSynced]` field; with Manual sync, establish ownership before writing and then call `RequestSerialization()`. Receivers may apply derived state in `OnDeserialization()` when needed, but that callback is not required for the field synchronization itself, and late joiners receive the current synced state.

The two supported forms below are intentionally in the same `UdonSharpBehaviour`:

```csharp
using System.Collections.Generic;
using System.Linq;
using UdonSharp;
using UnityEngine;

public class FieldInitializerExample : UdonSharpBehaviour
{
    // Form 1: LINQ and a lambda directly in the initializer.
    private readonly string[] numberLabels = Enumerable
        .Range(0, 101)
        .Select(value => $"No.{value:D3}")
        .ToArray();

    // Form 2: call a same-behaviour static helper that uses List<T>,
    // then convert the helper result into the final Udon-supported array.
    private readonly string[] squareLabels = CreateSquares(10)
        .Select(value => value.ToString())
        .ToArray();

    public static int[] CreateSquares(int count)
    {
        List<int> values = new List<int>();

        for (int index = 0; index < count; index++)
        {
            values.Add(index * index);
        }

        return values.ToArray();
    }

    public override void Interact()
    {
        // Udon runtime consumes only the generated arrays.
        Debug.Log(numberLabels[0]);
        Debug.Log(squareLabels[0]);
    }
}
```

These permissions apply only while generating field initial data. Calling `CreateSquares`, LINQ, lambdas, or `List<T>` from `Start()`, `Interact()`, or any other Udon runtime path remains unsupported.

Do not use an initializer for runtime randomness:

```csharp
// NG: this value is chosen during Editor evaluation and baked into the program.
private int seed = Random.Range(0, 100);

// OK: each instance generates its own value at runtime.
private int _seed;

private void Start()
{
    _seed = Random.Range(0, 100);
}
```

Keep deterministic field initializers limited to values that can be stored in the
compiled Udon program. The local/per-client `Start()` and lazy-init path above is
not a substitute for owner-generated shared state.

Keep this boundary strict:

- The final field type and value must be supported by Udon.
- Limit the expression and any helper it calls to pure initial value generation that does not depend on scene, runtime, or player state.
- Do not use `Networking.LocalPlayer` or scene references in an initializer.
- Constructors and field initializers may run on a loading thread while Unity loads a scene. Do not call main-thread-only Unity APIs such as `FindObjectsByType` from them.
- If a value needs current scene or player state, initialize it in `Start()` or through the lazy-init pattern below.

**Lazy Initialization Pattern** (for objects that may be inactive at Start):

```csharp
private Transform _target;
private bool _initialized;

private void EnsureInit()
{
    if (_initialized) return;
    var go = GameObject.Find("Target");
    if (go != null) _target = go.transform;
    _initialized = true;
}

public void _DoWork()
{
    EnsureInit();
    if (_target == null) return;
    // use _target
}
```

### Array Operations

Standard array utilities work as expected, but note that `Array.Resize` creates a new array:

```csharp
// Array.Resize creates a new array (ref parameter reflects this)
int[] arr = new int[5];
System.Array.Resize(ref arr, 10);
// arr now references the new 10-element array

// Array.Copy works as expected
int[] source = new int[] { 1, 2, 3 };
int[] dest = new int[3];
System.Array.Copy(source, dest, 3);
```

> **Predicate-based APIs** (`Array.FindAll`, `Array.Find`, etc.) are impractical in UdonSharp — see [`patterns-performance.md`](patterns-performance.md) `Array Filtering — Array.FindAll Alternative` for the temp-array filtering pattern.

### Extern Calls with out/ref Arguments

> **Verified (SDK 3.10.6):** In an extern call (for example `Physics.Raycast` / `Physics.SphereCast`), if an `out` / `ref` argument is a **member field** or a **forwarded `out` / `ref` parameter** — not a local variable — and any **later** argument is written as a property access, a method call, or a conditional expression, the `out` result can be silently overwritten: the call reports success while the `out` value is zeroed (for example `Raycast` returns `true` but `hit.collider` is `null`). Always receive `out` results in a **local variable**, and assign later arguments to locals first when they are not plain values.

---

## GetComponent and SDK Version Notes

### Raw UdonBehaviour: Cast Syntax Required

Generic `GetComponent<UdonBehaviour>()` is not exposed for the raw `UdonBehaviour` type; use the non-generic cast form:

```csharp
// WRONG (all SDK versions for raw UdonBehaviour)
UdonBehaviour ub = GetComponent<UdonBehaviour>();

// CORRECT - cast syntax
UdonBehaviour ub = (UdonBehaviour)GetComponent(typeof(UdonBehaviour));
```

### Generic GetComponent<T> for UdonSharpBehaviour Types

Generic `GetComponent<T>()` and `GetComponents<T>()` work for direct `UdonSharpBehaviour` subclasses and through inheritance hierarchies (supported since UdonSharp 1.0):

```csharp
// CORRECT - works for direct UdonSharpBehaviour subclasses
MyScript script = GetComponent<MyScript>();

// CORRECT - works through inheritance hierarchy
public class BaseGimmick : UdonSharpBehaviour { }
public class DerivedGimmick : BaseGimmick { }

BaseGimmick gimmick = GetComponent<BaseGimmick>();
DerivedGimmick derived = GetComponent<DerivedGimmick>();

// GetComponents (plural) also works
BaseGimmick[] all = GetComponents<BaseGimmick>();
```

---

## uGUI Button Event Registration

`Button.onClick.AddListener()` uses delegates, which are blocked. Button click events must be wired in the Unity Inspector.

```csharp
// WRONG - delegates not supported; throws at compile time
button.onClick.AddListener(() => _DoSomething());
button.onClick.AddListener(_DoSomething);

// CORRECT - wire in the Unity Inspector:
// 1. Select the Button GameObject
// 2. In OnClick(), click "+"
// 3. Drag the UdonBehaviour component into the object field
// 4. Select the dropdown: UdonBehaviour -> SendCustomEvent (string)
// 5. Enter the exact method name, e.g. "_OnButtonClicked"

public void _OnButtonClicked()
{
    // Called by the Inspector-configured OnClick event
}
```

---

## Unity Callback Override Rules

Unity lifecycle callbacks (`OnTriggerEnter`, `OnCollisionEnter`, etc.) must **not** use `override`.
VRChat network events (`OnPlayerJoined`, `OnOwnershipRequest`, etc.) **must** use `override`.

```csharp
// NG: override on Unity callback causes CS0115
// public override void OnTriggerEnter(Collider other) { }

// OK: Unity callbacks without override
public void OnTriggerEnter(Collider other) { }
public void OnCollisionEnter(Collision collision) { }
public void OnParticleCollision(GameObject other) { }

// OK: VRChat events require override
public override void OnPlayerJoined(VRCPlayerApi player) { }
public override void OnPlayerLeft(VRCPlayerApi player) { }
public override bool OnOwnershipRequest(VRCPlayerApi requester, VRCPlayerApi newOwner) => true;
```

---

## VRChat-Specific Types

| Type | Purpose | SDK Added |
|------|---------|-----------|
| `VRCPlayerApi` | Player information and actions | 3.0+ |
| `VRCStation` | Station/seat management | 3.0+ |
| `VRCPickup` | Pickup object handling | 3.0+ |
| `VRCAvatarParameterDriver` | Avatar parameter control | 3.0+ |
| `VRCUrl` | URL handling for downloads | 3.0+ |
| `DataList` | Generic-like ordered list | 3.7.1+ |
| `DataDictionary` | Generic-like key-value map | 3.7.1+ |
| `DataToken` | Type-safe data container | 3.7.1+ |

---

## Known Limitations and Caveats

### Prefab Field Changes

Changes to serialized fields on prefabs do NOT propagate to scene instances automatically. This is a Unity limitation that affects UdonSharp as well.

**Workaround**: After modifying a prefab, manually update instances or use `PrefabUtility.ApplyPrefabInstance` in editor scripts.

### Public Method Lookup Cost

Udon dispatches events (like `SendCustomEvent`) by searching public method names as strings. Having many public methods increases dispatch time. Keep methods `private` unless they need to be accessible from other UdonBehaviours or from the Inspector.

### String Sync Limit

Synced `string` fields (`[UdonSynced]`) are encoded at 2 bytes per character. There is no separate per-string character limit; the practical limit is set by the sync mode's per-serialization buffer:

- **Continuous sync**: ~200 bytes shared across all synced fields on the behaviour. A single synced string can consume the entire budget quickly (e.g., a 100-character string = 200 bytes), leaving no room for other fields.
- **Manual sync**: 280,496 bytes (~280KB) per serialization, allowing much larger strings.

For Continuous sync, keep synced strings very short or switch to Manual sync.

---

## Quick Validation Checklist

Before compiling UdonSharp code, verify:

- [ ] No `List<T>` or `Dictionary<T,K>` usage in Udon runtime code
- [ ] No `interface` declarations
- [ ] String-dispatched event entries are public and parameterless; `[NetworkCallable]` names have no overloads
- [ ] No `try`/`catch` blocks
- [ ] No `async`/`await` or `yield return`
- [ ] No LINQ queries (`.Where()`, `.Select()`, etc.) in Udon runtime code
- [ ] No lambda expressions (`=>` in variable context) in Udon runtime code
- [ ] Editor-evaluated field initializers produce a final Udon-supported value without scene/player/runtime state or main-thread-only Unity APIs
- [ ] No `System.IO` or `System.Net` usage
- [ ] All recursive methods have `[RecursiveMethod]` attribute
- [ ] Struct methods: using return values, not relying on in-place mutation
- [ ] Unity callbacks (OnTriggerEnter, etc.) do not have `override`
- [ ] VRChat event callbacks (OnPlayerJoined, etc.) do have `override`
- [ ] `Button.onClick` not used; events configured in Inspector

## Advanced Constraint Workarounds

### Object Array Pseudo-Struct (Multi-Field State Container)

UdonSharp lacks custom constructors, user-defined structs, and generics. When you need a reusable data object
that holds multiple typed fields per slot (e.g., per-pointer touch state, per-player session data), there is no
direct equivalent of a C# struct or class constructor.

> **Cross-reference**: The full pseudo-struct pattern with additional usage examples is also documented in
> [patterns-utilities.md](patterns-utilities.md).

**Workaround**: Pack multiple typed arrays into an `object[]`, then cast the whole array to an `UdonSharpBehaviour`
type. This exploits the fact that UdonVM stores UdonSharpBehaviour references as plain objects at runtime, allowing
the cast chain `(MyType)(object)objectArray` to succeed. Each index in the `object[]` represents a "field" of the
pseudo-struct, and each element is a typed array where the array index represents the slot (instance).

**Why this works**: UdonVM does not perform strict type checking on `object` casts at the level that standard CLR
does. The `UdonSharpBehaviour` type reference becomes a handle to the underlying `object[]`, which can be cast back
to access the typed arrays inside.

**Complete Example -- Multi-Pointer Touch State Container:**

```csharp
using UdonSharp;
using UnityEngine;
using UnityEngine.UI;
using VRC.SDKBase;

// The "struct" type -- the class body contains only the factory method.
// No fields are declared here; all state lives in the object[] created by New().
[AddComponentMenu("")]
[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class PointerState : UdonSharpBehaviour
{
    /// <summary>
    /// Creates a new pseudo-struct with per-slot arrays for the given capacity.
    /// Each slot represents one pointer/finger that can interact simultaneously.
    /// </summary>
    public static PointerState New(int slotCount)
    {
        // Field 0: the UI element each pointer is currently touching
        Graphic[] activeGraphics = new Graphic[slotCount];
        // Field 1: world-space position where the pointer first made contact
        Vector3[] startPositions = new Vector3[slotCount];
        // Field 2: cumulative drag distance for each pointer
        float[] dragDistances = new float[slotCount];
        // Field 3: whether each slot is currently active
        bool[] isActive = new bool[slotCount];

        object[] buffer = new object[]
        {
            activeGraphics,   // index 0
            startPositions,   // index 1
            dragDistances,    // index 2
            isActive          // index 3
        };

        // Cast the object[] to the UdonSharpBehaviour type.
        // This is the key trick: UdonVM allows this reinterpret cast.
        return (PointerState)(object)buffer;
    }
}

// Typed accessors are defined as plain static methods with an explicit first parameter
// on a separate UdonSharpBehaviour, keeping the pseudo-struct pattern free of
// static-class scaffolding.
[AddComponentMenu("")]
[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class PointerStateExt : UdonSharpBehaviour
{
    // --- Field 0: ActiveGraphic ---

    public static Graphic GetActiveGraphic(PointerState self, int slot)
    {
        return ((Graphic[])((object[])(object)self)[0])[slot];
    }

    public static void SetActiveGraphic(PointerState self, int slot, Graphic graphic)
    {
        ((Graphic[])((object[])(object)self)[0])[slot] = graphic;
    }

    // --- Field 1: StartPosition ---

    public static Vector3 GetStartPosition(PointerState self, int slot)
    {
        return ((Vector3[])((object[])(object)self)[1])[slot];
    }

    public static void SetStartPosition(PointerState self, int slot, Vector3 position)
    {
        ((Vector3[])((object[])(object)self)[1])[slot] = position;
    }

    // --- Field 2: DragDistance ---

    public static float GetDragDistance(PointerState self, int slot)
    {
        return ((float[])((object[])(object)self)[2])[slot];
    }

    public static void SetDragDistance(PointerState self, int slot, float distance)
    {
        ((float[])((object[])(object)self)[2])[slot] = distance;
    }

    // --- Field 3: IsActive ---

    public static bool GetIsActive(PointerState self, int slot)
    {
        return ((bool[])((object[])(object)self)[3])[slot];
    }

    public static void SetIsActive(PointerState self, int slot, bool active)
    {
        ((bool[])((object[])(object)self)[3])[slot] = active;
    }

    // --- Lifecycle Methods ---

    /// <summary>
    /// Initializes a slot when a pointer begins interaction.
    /// </summary>
    public static void InitSlot(PointerState self, int slot, Graphic graphic, Vector3 worldPosition)
    {
        ClearSlot(self, slot);
        SetActiveGraphic(self, slot, graphic);
        SetStartPosition(self, slot, worldPosition);
        SetDragDistance(self, slot, 0f);
        SetIsActive(self, slot, true);
    }

    /// <summary>
    /// Resets all fields for a slot to default values.
    /// </summary>
    public static void ClearSlot(PointerState self, int slot)
    {
        SetActiveGraphic(self, slot, null);
        SetStartPosition(self, slot, Vector3.zero);
        SetDragDistance(self, slot, 0f);
        SetIsActive(self, slot, false);
    }
}

// Usage in a manager script
public class InputManager : UdonSharpBehaviour
{
    private PointerState _pointerState;
    private const int MaxPointers = 16;

    void Start()
    {
        // Create the pseudo-struct with capacity for 16 simultaneous pointers
        _pointerState = PointerState.New(MaxPointers);
    }

    public void OnPointerDown(int pointerIndex, Graphic hitGraphic, Vector3 worldPos)
    {
        if (pointerIndex < 0 || pointerIndex >= MaxPointers) return;
        PointerStateExt.InitSlot(_pointerState, pointerIndex, hitGraphic, worldPos);
    }

    public void OnPointerUp(int pointerIndex)
    {
        if (pointerIndex < 0 || pointerIndex >= MaxPointers) return;
        if (!PointerStateExt.GetIsActive(_pointerState, pointerIndex)) return;

        float totalDrag = PointerStateExt.GetDragDistance(_pointerState, pointerIndex);
        Debug.Log($"[InputManager] Pointer {pointerIndex} released after {totalDrag:F2} units of drag");

        PointerStateExt.ClearSlot(_pointerState, pointerIndex);
    }

    public void OnPointerMove(int pointerIndex, Vector3 currentWorldPos)
    {
        if (pointerIndex < 0 || pointerIndex >= MaxPointers) return;
        if (!PointerStateExt.GetIsActive(_pointerState, pointerIndex)) return;

        Vector3 startPos = PointerStateExt.GetStartPosition(_pointerState, pointerIndex);
        float distance = Vector3.Distance(startPos, currentWorldPos);
        PointerStateExt.SetDragDistance(_pointerState, pointerIndex, distance);
    }
}
```

**Pattern Summary:**

| Element | Purpose |
|---------|---------|
| `UdonSharpBehaviour` subclass | Type identity for the pseudo-struct; holds only the `New()` factory |
| `New(int count)` static method | Factory that creates the `object[]` and casts it to the type |
| `object[]` buffer | Holds one typed array per "field" at each index |
| `(T)(object)buffer` cast | Reinterprets the `object[]` as the UdonSharpBehaviour type |
| Static methods in `PointerStateExt` | Provide typed get/set accessors with the reverse cast chain |
| `InitSlot` / `ClearSlot` | Lifecycle methods to set up and tear down per-slot state |

**Caveats:**

- **Cast chain performance**: Each accessor performs `(object) -> object[] -> T[] -> element`. This involves
  multiple unboxing steps per access. Avoid calling accessors in tight per-frame loops over large arrays.
  If performance is critical, cache the inner typed array locally:
  ```csharp
  // Cache for hot-path iteration
  float[] distances = (float[])((object[])(object)_pointerState)[2];
  for (int i = 0; i < MaxPointers; i++)
  {
      if (distances[i] > threshold) { /* ... */ }
  }
  ```
- **Debugging difficulty**: The pseudo-struct does not appear in the Unity Inspector. You cannot inspect field
  values through the normal UdonSharp variable display. Add explicit `Debug.Log` calls during development.
- **No compile-time safety on field indices**: Using integer indices (`[0]`, `[1]`, etc.) for field access is
  error-prone. Keep the mapping documented in the `New()` method comments and never access the `object[]`
  directly outside the static accessor methods.
- **Not serializable**: The pseudo-struct cannot be saved to the scene or synced over the network. It is
  purely a runtime data structure.

---

### Independent VRCUrl Initial Values

`VRCUrl.Empty` returns a shared instance; it does not create a fresh empty URL on each access.
Do not use it to initialize any UdonSharp field that needs an independent initial value. This
includes `[SerializeField]`, `[UdonSynced]`, and ordinary private fields. With SDK 3.10.4,
Inspector overrides backed by this shared value can appear in another field, array element, or
GameObject that uses the same UdonSharp program. Create a separate `new VRCUrl("")` for each
field and each array element instead:

```csharp
private VRCUrl _localUrl = new VRCUrl("");
[SerializeField] private VRCUrl _primaryUrl = new VRCUrl("");
[UdonSynced] private VRCUrl _syncedUrl = new VRCUrl("");
[SerializeField] private VRCUrl[] _urls = new VRCUrl[]
{
    new VRCUrl(""),
    new VRCUrl(""),
};
```

This rule is specific to independent initial values on UdonSharp fields. Runtime returns, resets,
and assignments that only need an empty sentinel may still use `VRCUrl.Empty`.

---

### Synced VRCUrl Lists

`VRCUrl[]` syncs like any other supported array type. VRChat 2021.3.2's release notes state
"Udon can now sync `String` arrays and `VRCUrl` arrays", and `VRCUrl[]` is present in the SDK 3.10.4
syncable-type list (`UdonNetworkTypes.CanSync`). Use Manual sync (Continuous does not support
arrays) and always initialize the field -- an uninitialized synced array prevents the behaviour
from syncing.

```csharp
[UdonSynced] private VRCUrl[] _urls = new VRCUrl[0]; // Manual sync behaviour
```

The example below uses individual fixed slots instead of an array -- a bounded-capacity variant.
Fixed slots bound capacity and make the maximum list size explicit; they are a design choice for
predictable limits, not a workaround for unsupported array sync. The JSON metadata pattern (sender
name, timestamp, content type via `VRCJson`) applies equally to either layout.

**Complete Example -- Fixed-Slot Synced URL List with Metadata:**

```csharp
using UdonSharp;
using UnityEngine;
using VRC.SDK3.Data;
using VRC.SDKBase;

[UdonBehaviourSyncMode(BehaviourSyncMode.Manual)]
public class SyncedUrlList : UdonSharpBehaviour
{
    private const int MaxUrls = 8;

    // Fixed slots cap the list at MaxUrls; a plain VRCUrl[] field also syncs.
    [UdonSynced] private VRCUrl SyncedUrl_0 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_1 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_2 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_3 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_4 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_5 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_6 = new VRCUrl("");
    [UdonSynced] private VRCUrl SyncedUrl_7 = new VRCUrl("");

    // Metadata for all URLs synced as a single JSON string.
    // Format: [[timestamp, typeId, "senderName"], ...]
    [UdonSynced] private string SyncedMetadataJson = "[]";

    // Local cache of parsed metadata
    private DataList _metadataList;

    // Pending operation state (used when ownership transfer is in progress)
    private bool _pendingAdd = false;
    private VRCUrl _pendingAddUrl;
    private int _pendingAddType;
    private bool _pendingRemove = false;
    private int _pendingRemoveIndex;

    // --- Index-to-Field Accessor (Set) ---

    private void SetUrlAtIndex(int index, VRCUrl url)
    {
        switch (index)
        {
            case 0: SyncedUrl_0 = url; break;
            case 1: SyncedUrl_1 = url; break;
            case 2: SyncedUrl_2 = url; break;
            case 3: SyncedUrl_3 = url; break;
            case 4: SyncedUrl_4 = url; break;
            case 5: SyncedUrl_5 = url; break;
            case 6: SyncedUrl_6 = url; break;
            case 7: SyncedUrl_7 = url; break;
            default:
                Debug.LogWarning($"[SyncedUrlList] Index {index} out of range (max {MaxUrls - 1})");
                break;
        }
    }

    // --- Index-to-Field Accessor (Get) ---

    private VRCUrl GetUrlAtIndex(int index)
    {
        switch (index)
        {
            case 0: return SyncedUrl_0;
            case 1: return SyncedUrl_1;
            case 2: return SyncedUrl_2;
            case 3: return SyncedUrl_3;
            case 4: return SyncedUrl_4;
            case 5: return SyncedUrl_5;
            case 6: return SyncedUrl_6;
            case 7: return SyncedUrl_7;
            default: return VRCUrl.Empty;
        }
    }

    // --- Public API ---

    /// <summary>
    /// Adds a URL with metadata. Takes ownership, updates synced state, and requests serialization.
    /// </summary>
    public bool AddUrl(VRCUrl url, int contentType)
    {
        if (!ParseMetadata()) return false;

        if (_metadataList.Count >= MaxUrls)
        {
            Debug.LogWarning("[SyncedUrlList] URL list is full");
            return false;
        }

        if (!Networking.IsOwner(gameObject))
        {
            // Defer until ownership is confirmed
            _pendingAdd = true;
            _pendingAddUrl = url;
            _pendingAddType = contentType;
            _pendingRemove = false;
            Networking.SetOwner(Networking.LocalPlayer, gameObject);
            return true;
        }

        ExecuteAddUrl(url, contentType);
        return true;
    }

    private void ExecuteAddUrl(VRCUrl url, int contentType)
    {
        if (!ParseMetadata()) return;
        if (_metadataList.Count >= MaxUrls) return;

        // Build metadata entry: [timestamp, contentType, senderName]
        long timestamp = System.DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
        string senderName = Networking.LocalPlayer.displayName;

        DataList entry = new DataList();
        entry.Add(timestamp);
        entry.Add(contentType);
        entry.Add(senderName);

        _metadataList.Add(entry);

        // Store URL at the new index
        int newIndex = _metadataList.Count - 1;
        SetUrlAtIndex(newIndex, url);

        // Serialize metadata to JSON
        if (!SerializeMetadata()) return;

        RequestSerialization();
    }

    /// <summary>
    /// Removes a URL by index. Shifts subsequent URLs down to fill the gap.
    /// </summary>
    public bool RemoveUrl(int removeIndex)
    {
        if (!ParseMetadata()) return false;
        if (removeIndex < 0 || removeIndex >= _metadataList.Count) return false;

        if (!Networking.IsOwner(gameObject))
        {
            // Defer until ownership is confirmed
            _pendingRemove = true;
            _pendingRemoveIndex = removeIndex;
            _pendingAdd = false;
            Networking.SetOwner(Networking.LocalPlayer, gameObject);
            return true;
        }

        ExecuteRemoveUrl(removeIndex);
        return true;
    }

    private void ExecuteRemoveUrl(int removeIndex)
    {
        if (!ParseMetadata()) return;
        if (removeIndex < 0 || removeIndex >= _metadataList.Count) return;

        _metadataList.RemoveAt(removeIndex);

        // Shift URL fields down to fill the gap
        for (int i = removeIndex; i < _metadataList.Count; i++)
        {
            SetUrlAtIndex(i, GetUrlAtIndex(i + 1));
        }
        // Clear the last slot
        SetUrlAtIndex(_metadataList.Count, VRCUrl.Empty);

        if (!SerializeMetadata()) return;

        RequestSerialization();
    }

    public override void OnOwnershipTransferred(VRCPlayerApi player)
    {
        if (!player.isLocal) return;

        if (_pendingAdd)
        {
            _pendingAdd = false;
            ExecuteAddUrl(_pendingAddUrl, _pendingAddType);
        }
        else if (_pendingRemove)
        {
            _pendingRemove = false;
            ExecuteRemoveUrl(_pendingRemoveIndex);
        }
    }

    /// <summary>
    /// Returns the VRCUrl at the given index.
    /// </summary>
    public VRCUrl GetUrl(int index)
    {
        return GetUrlAtIndex(index);
    }

    /// <summary>
    /// Returns the current number of stored URLs.
    /// </summary>
    public int _GetCount()
    {
        if (!ParseMetadata()) return 0;
        return _metadataList.Count;
    }

    // --- Deserialization (receiving sync from owner) ---

    public override void OnDeserialization()
    {
        if (!ParseMetadata())
        {
            Debug.LogWarning("[SyncedUrlList] Failed to parse metadata on deserialization");
            return;
        }

        // URLs are automatically synced via their individual [UdonSynced] fields.
        // Metadata is parsed from the JSON string above.
        // Notify listeners or update UI here.
        Debug.Log($"[SyncedUrlList] Received {_metadataList.Count} URLs");
    }

    // --- Internal Helpers ---

    private bool ParseMetadata()
    {
        if (VRCJson.TryDeserializeFromJson(SyncedMetadataJson, out DataToken token))
        {
            _metadataList = token.DataList;
            return true;
        }
        Debug.LogError("[SyncedUrlList] Failed to deserialize metadata JSON");
        return false;
    }

    private bool SerializeMetadata()
    {
        if (VRCJson.TrySerializeToJson(_metadataList, JsonExportType.Minify, out DataToken token))
        {
            SyncedMetadataJson = token.String;
            return true;
        }
        Debug.LogError("[SyncedUrlList] Failed to serialize metadata JSON");
        return false;
    }
}
```

**Pattern Summary:**

| Element | Purpose |
|---------|---------|
| Individual `[UdonSynced] VRCUrl` fields | Fixed-slot, bounded-capacity alternative when the maximum list size should be explicit; `VRCUrl[]` remains syncable |
| `switch`-based get/set methods | Maps runtime index to the correct field |
| `[UdonSynced] string` for metadata | JSON-encoded array of `[timestamp, type, sender]` entries |
| `VRCJson.TrySerializeToJson` / `TryDeserializeFromJson` | Serialization of structured metadata into a single synced string |
| `OnDeserialization` | Handles incoming sync data on non-owner clients |
| Pending-operation + `OnOwnershipTransferred` | Carries multi-step deferred operation parameters (Add vs Remove) from the request site to the callback. |

> *Note: `Networking.SetOwner` is locally immediate (post-2021.2.2), so this pattern is not required for ownership timing — it survives because it cleanly carries the operation context from the request site into the callback. See [networking-antipatterns.md §1](networking-antipatterns.md#1-ownership-race-condition) for the immediate-after-SetOwner alternative when no parameter passing is needed.*

**Bandwidth and Performance Considerations:**

- **Each `[UdonSynced]` field contributes to sync payload size.** VRCUrl fields are serialized as strings
  (the full URL text). With Manual sync mode, all synced fields are sent together in one `RequestSerialization`
  call, even if only one URL changed.
- **Recommended capacity: 8-16 fields** for most use cases. Going beyond 16 significantly increases the per-sync
  payload. At 64 fields, the sync payload can become large enough to cause noticeable latency, especially in
  worlds with many synced objects.
- **Metadata as JSON is bandwidth-efficient**: A single `[UdonSynced] string` holding structured JSON is far
  cheaper than syncing individual metadata fields (sender, timestamp, type) per URL slot.
- **Deletion requires shifting**: When removing a URL from the middle, all subsequent URL fields must be
  reassigned (shifted down). This is an O(n) operation on synced fields. For frequently modified lists, consider
  using a "soft delete" flag in the metadata instead of physically shifting.
- **Late-joiner sync**: All `[UdonSynced]` fields are automatically sent to late joiners and can be
  applied in `OnDeserialization()` as needed. No join callback or manual resend is required for unchanged state.

---

## See Also

- [api.md](api.md) - VRChat-specific types and VRC Constraint API available in UdonSharp
- [troubleshooting.md](troubleshooting.md) - Common compile and runtime errors with UdonSharp constraints
