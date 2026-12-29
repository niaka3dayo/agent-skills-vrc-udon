# UdonSharp Troubleshooting Guide

Common errors, causes, and solutions for VRChat UdonSharp development.

SDK version labels in this reference mark when a feature was introduced. The active target and the support policy are in [SKILL.md](../SKILL.md#sdk-versions).

## Table of Contents

- [Compile Errors](#compile-errors)
- [Runtime Errors](#runtime-errors)
- [Networking Issues](#networking-issues)
- [NetworkCallable Issues (SDK 3.8.1+)](#networkcallable-issues-sdk-381)
- [Persistence Issues (SDK 3.7.4+)](#persistence-issues-sdk-374)
- [Dynamics Issues (SDK 3.10.0+)](#dynamics-issues-sdk-3100)
- [VRCStation + Trigger Detection Issues](#vrcstation--trigger-detection-issues)
- [Editor Issues](#editor-issues)
- [Performance Issues](#performance-issues)
- [Common Pitfalls](#common-pitfalls)
- [Debugging Techniques](#debugging-techniques)
- [Quick Reference: Error -> Solution](#quick-reference-error---solution)
- [Resources](#resources)
- [Investigation Steps for Unknown Errors](#investigation-steps-for-unknown-errors)
- [See Also](#see-also-1)

---

## Compile Errors

### "UdonSharp does not support X"

**Symptoms:**

```text

UdonSharpException: UdonSharp does not currently support [feature]

```

**Common features unsupported in Udon runtime code:**

| Feature | Alternative |
|---------|-------------|
| `async/await` | `SendCustomEventDelayedSeconds()` |
| `yield return` / coroutines | `SendCustomEventDelayedSeconds()` |
| Generics `List<T>` | Arrays `T[]` or `DataList`; an Editor-evaluated field initializer may use `List<T>` only to generate a final Udon-supported value |
| LINQ / lambdas | Manual loops / named methods; the same limited field initializer exception applies |
| `dynamic` | Explicit types |
| Multi-dimensional arrays `T[,]` | Jagged arrays `T[][]` |
| Delegates / Events | `SendCustomEvent()` |
| `nameof()` on types from blocked namespaces (e.g., `System.Net.HttpWebRequest`) | String literals (`"HttpWebRequest"`); `nameof()` works normally for UdonSharp-compatible types and method/property names |
| `try/catch/finally` | Validate inputs, null checks |

**Solution:**
Use the alternatives documented. See `constraints.md` for the complete list.

---

### "The type or namespace 'X' could not be found"

**Symptoms:**

```text

CS0246: The type or namespace name 'List' could not be found

```

**Causes:**
1. Using an unsupported System type
2. Missing `using` directive
3. Assembly definition issues

**Solution:**

```csharp

// Wrong in Udon runtime code - List<T> is not supported there
using System.Collections.Generic;
List<int> numbers = new List<int>();

// Correct - Use arrays
int[] numbers = new int[10];

// Or use DataList for dynamic sizing
DataList list = new DataList();
list.Add(new DataToken(42));

```

---

### "'UdonSharpBehaviour' does not contain a definition for 'X'"

**Symptoms:**

```text

CS1061: 'UdonSharpBehaviour' does not contain a definition for 'StartCoroutine'

```

**Cause:** Attempting to use MonoBehaviour methods not exposed to Udon.

**Common unexposed methods and alternatives:**

| Unexposed method | Alternative |
|----------------|-------------|
| `StartCoroutine()` | `SendCustomEventDelayedSeconds()` |
| `StopCoroutine()` | Boolean flag check |
| `Invoke()` | `SendCustomEvent()` |
| `InvokeRepeating()` | `SendCustomEventDelayedSeconds()` loop |
| `GetComponentsInChildren<T>()` | Inspector references or manual search |
| `FindObjectOfType<T>()` | Inspector references |

---

### "Field 'X' is not serializable"

**Symptoms:**

```text

UdonSharp: Field 'X' is not serializable

```

**Cause:** Attempting to sync an unsupported type.

**Syncable types:**
- Primitives: `bool`, `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`, `double`, `char`
- Strings: `string`
- Unity types: `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color`, `Color32`
- Arrays of above types

**Not syncable:**
- Custom classes/structs
- `GameObject`, `Transform`
- `VRCPlayerApi`

**Solution:**

```csharp

// Wrong - Cannot sync VRCPlayerApi
[UdonSynced] private VRCPlayerApi targetPlayer;

// Correct - Sync player ID instead
[UdonSynced] private int targetPlayerId;

public VRCPlayerApi _GetTargetPlayer()
{
    return VRCPlayerApi.GetPlayerById(targetPlayerId);
}

```

---

## Runtime Errors

### "NullReferenceException"

**Symptoms:**

```text

NullReferenceException: Object reference not set to an instance of an object

```

**Common causes:**
1. Inspector references not assigned
2. Calling `GetComponent()` on the wrong object
3. Player left during an operation
4. Object was destroyed

**Solution:**

```csharp

// Always validate Inspector references
void Start()
{
    if (targetObject == null)
    {
        Debug.LogError($"[{gameObject.name}] targetObject is not assigned!");
        enabled = false;
        return;
    }
}

// Always check player validity
public override void OnPlayerTriggerEnter(VRCPlayerApi player)
{
    if (player == null || !player.IsValid())
    {
        return;
    }
    // Safe to use player
}

// Check before accessing synced player
public void _DoSomethingWithPlayer()
{
    VRCPlayerApi player = VRCPlayerApi.GetPlayerById(syncedPlayerId);
    if (player == null || !player.IsValid())
    {
        Debug.LogWarning("Player no longer valid");
        return;
    }
    // Safe to use player
}

```

---

### "SendCustomEvent: Method 'X' not found"

**Symptoms:**

```text

[UdonBehaviour] SendCustomEvent: Method '_MyMethod' not found

```

**Causes:**
1. Typo in method name
2. Method is private (must be public)
3. Method has parameters (not supported)

**Solution:**

```csharp

// Wrong - Method is private
private void _MyMethod() { }

// Wrong - Method has parameters
public void _MyMethod(int value) { }

// Correct - Public, parameterless
public void _MyMethod() { }

// For passing data, use SetProgramVariable first
otherScript.SetProgramVariable("inputValue", 42);
otherScript.SendCustomEvent("_ProcessInput");

```

---

### "Heap ran out of memory"

**Symptoms:**

```text

Udon heap ran out of memory

```

**Causes:**
1. Creating large numbers of objects in loops
2. Arrays that are too large
3. String concatenation in loops
4. Memory leaks from arrays that are not cleared

**Solution:**

```csharp

// Wrong - Creates new array every frame
void Update()
{
    VRCPlayerApi[] players = new VRCPlayerApi[VRCPlayerApi.GetPlayerCount()];
    VRCPlayerApi.GetPlayers(players);
}

// Correct - Reuse array, resize when needed
private VRCPlayerApi[] _playerCache;
private int _lastPlayerCount = 0;

void Update()
{
    int currentCount = VRCPlayerApi.GetPlayerCount();
    if (_playerCache == null || _playerCache.Length < currentCount)
    {
        _playerCache = new VRCPlayerApi[currentCount + 10]; // Buffer
    }
    VRCPlayerApi.GetPlayers(_playerCache);
}

// Wrong - String concatenation creates garbage
string result = "";
for (int i = 0; i < 100; i++)
{
    result += i.ToString(); // Creates new string each iteration
}

// Correct - Use char array or limit concatenation
// For display purposes, just show final result

```

---

### "ArrayIndexOutOfRangeException"

**Symptoms:**

```text

IndexOutOfRangeException: Index was outside the bounds of the array

```

**Common causes:**
1. Array not initialized
2. Off-by-one errors
3. Player count changed during iteration

**Solution:**

```csharp

// Always check array bounds
public void ProcessArray(int[] data)
{
    if (data == null || data.Length == 0)
    {
        return;
    }

    for (int i = 0; i < data.Length; i++)
    {
        // Safe access
    }
}

// Be careful with player arrays
public override void OnPlayerLeft(VRCPlayerApi player)
{
    // GetPlayers() count has already changed!
    // Cache count before iteration if needed
}

```

---

## Networking Issues

### Variables Not Syncing

**Symptoms:**
- `[UdonSynced]` variables not updating on other clients
- State differs between players

**Checklist:**

1. **Is the variable properly marked?**

```csharp

// Correct
[UdonSynced] private int myValue;

```

2. **Is the type syncable?** (See syncable types above)

3. **Did you call RequestSerialization()?**

```csharp

public void _ChangeValue()
{
    myValue = 42;
    RequestSerialization(); // Required for Manual sync mode!
}

```

4. **Do you have ownership?**

```csharp

public void _ChangeValue()
{
    if (!Networking.IsOwner(gameObject))
    {
        Networking.SetOwner(Networking.LocalPlayer, gameObject);
    }
    myValue = 42;
    RequestSerialization();
}

```

5. **Check sync mode:**

```csharp

// For infrequent changes (buttons, toggles)
[UdonBehaviourSyncMode(BehaviourSyncMode.Manual)]

// For continuous changes (position, rotation)
[UdonBehaviourSyncMode(BehaviourSyncMode.Continuous)]

```

6. **Check synced-field layout**: If the owner's `OnPostSerialization` reports `success=True` and `OnDeserialization` runs, yet non-owners and late joiners keep initial values, see [networking.md](networking.md#synced-variables-can-silently-fail-to-arrive).

---

### FieldChangeCallback Not Firing

**Symptoms:** Property setter not called during synchronization.

**Checklist:**

1. **Correct attribute syntax?**

```csharp

// Correct - nameof() points to PROPERTY
[UdonSynced, FieldChangeCallback(nameof(MyProperty))]
private int _myValue;

public int MyProperty
{
    get => _myValue;
    set
    {
        _myValue = value;
        OnValueChanged();
    }
}

```

2. **Using property everywhere locally?**

```csharp

// Wrong - Bypasses callback
_myValue = 10;

// Correct - Uses property
MyProperty = 10;

```

3. **Sync mode compatibility:**
   - Works with `Manual` sync mode
   - May have timing issues with `Continuous`

---

### Synced Array Callback Silent Failure

**Symptom:** A remote client receives a new `[UdonSynced]` array, but the
property setter and its `FieldChangeCallback` side effects do not run.

`OnVariableChanged` does not fire for array-content changes. Do not rely on it
for same-length element changes, array reassignments, and array length changes;
the safe receive hook is `OnDeserialization()` for all three cases. This is a
silent failure: the array can contain the new values while local UI or other
derived state still shows the old projection.

Use one idempotent `ApplyValues()` method on both paths:

```csharp
[UdonSynced] private int[] _syncedValues = new int[4];

public void _SetValues(int[] values)
{
    if (values == null) return;

    if (!Networking.IsOwner(gameObject))
        Networking.SetOwner(Networking.LocalPlayer, gameObject);

    _syncedValues = values;
    ApplyValues();
    RequestSerialization();
}

public override void OnDeserialization()
{
    ApplyValues();
}

private void ApplyValues()
{
    if (_syncedValues == null) return;
    // Rebuild UI or other derived state from the current snapshot.
}
```

The owner calls `ApplyValues()` immediately after changing the array and calls
`RequestSerialization()` once after the complete Manual-sync update. A revision
guard is optional for non-idempotent effects only; it does not provide packet
ordering or stale-packet rejection. For a late joiner, the first
`OnDeserialization()` contains the current revision and may represent a
historical one-shot. Run durable `ApplyValues()` first, then baseline that first
revision without the one-shot; only later revisions should call it.

---

### Ownership Transfer Race Conditions

**Problem:** Multiple players attempting to take ownership simultaneously.

**Symptoms:**
- Unexpected ownership changes
- State desynchronization
- Loser's local write is overwritten when the concurrent winner's serialization arrives

**Solution:**

`Networking.SetOwner` is **locally immediate** on the calling client — `Networking.IsOwner(gameObject)` returns `true` synchronously after the call. There is no need to defer the action to `OnOwnershipTransferred`. Concurrent callers each succeed locally; the network resolves the durable owner by arrival order, and the loser's write is overwritten on the next deserialization. Guard writes with `IsOwner` and accept that property of the network.

```csharp

public override void Interact()
{
    if (!Networking.IsOwner(gameObject))
    {
        // SetOwner is locally immediate; IsOwner is true after this returns.
        Networking.SetOwner(Networking.LocalPlayer, gameObject);
    }

    DoAction();
}

private void DoAction()
{
    // IsOwner is true on this frame after SetOwner; safe to write
    // synced variables here.
    RequestSerialization();
}

```

> For owner-side protection during critical actions (e.g., reject ownership requests mid-transaction), use `OnOwnershipRequest` — see [networking.md §"Ownership Arbitration with OnOwnershipRequest"](networking.md#ownership-arbitration-with-onownershiprequest).

---

### Late Joiner State Issues

**Problem:** Late joiners do not see the correct state.

**Solution:**

Late joiners automatically receive the current synced values. Read them in
`OnDeserialization()`, which runs after the snapshot is applied, and use that
callback to apply derived state. `Start()` runs before the first deserialization,
so do not read synced variables there. Do not call `RequestSerialization()` just
because a player joined; serialize only after an actual owner-side state change.

```csharp

public override void OnDeserialization()
{
    ApplyState();
}

```

---

## NetworkCallable Issues (SDK 3.8.1+)

`[NetworkCallable]` requires `using VRC.SDK3.UdonNetworkCalling;`. If Unity reports `The type or namespace name 'NetworkCallable' could not be found`, add that using to the script.

### "Method 'X' is not network callable"

**Symptoms:**

```text

Method 'X' cannot be called as a network event

```

**Causes:**
1. Missing `[NetworkCallable]` attribute
2. Method is not `public`
3. Method is `static`, `virtual`, or `override`
4. Method has more than 8 parameters

**Solution:**

```text

// WRONG
public void _MyMethod(int value) { } // Missing attribute

private void _MyMethod(int value) { } // Private

```

```csharp

// CORRECT
[NetworkCallable]
public void _MyMethod(int value) { }

```

---

### NetworkCallable Parameters Not Received

**Symptoms:** Parameters arrive as default values (0, null, etc.)

**Causes:**
1. Parameter type is not syncable
2. Rate limit exceeded
3. SDK version mismatch

**Checklist:**
1. Verify parameter types are syncable (int, float, string, Vector3, etc.)
2. Check rate limits (default 5/sec, max 100/sec)
3. Ensure all clients are on SDK 3.8.1+

```text

// WRONG - VRCPlayerApi is not syncable
[NetworkCallable]
public void _SetTarget(VRCPlayerApi player) { }

```

```csharp

// CORRECT - Use a bounded ID parameter and derive authorization from the caller context
[NetworkCallable(1)]
public void _SetTarget(int playerId)
{
    if (!NetworkCalling.InNetworkCall) return;

    VRCPlayerApi caller = NetworkCalling.CallingPlayer;
    if (caller == null || !caller.IsValid()) return;

    VRCPlayerApi owner = Networking.GetOwner(gameObject);
    if (owner == null || !owner.IsValid()) return;
    if (caller.playerId != owner.playerId) return;

    VRCPlayerApi target = VRCPlayerApi.GetPlayerById(playerId);
    if (target == null || !target.IsValid()) return;
    _ApplyTarget(target);
}

```

---

### NetworkCallable Rate Limit Exceeded

**Symptoms:** Excess remote sends remain queued on the sender and arrive later than expected. Local/self execution is not paced. A documented version-mismatch case can drop events when clients in one instance use different declared rates.

**Solution:**

```csharp

private const float ReceiverCooldown = 0.1f;
private float lastAcceptedEventTime = float.MinValue;

// Use the lowest sender rate the effect needs and bound receiver work separately.
[NetworkCallable(10)]
public void _HighFrequencyEvent(float value)
{
    if (!NetworkCalling.InNetworkCall) return;

    VRCPlayerApi caller = NetworkCalling.CallingPlayer;
    if (caller == null || !caller.IsValid()) return;

    // Open diagnostic policy: any valid caller may submit a normalized value.
    if (value < 0f || value > 1f) return;
    if (Time.time - lastAcceptedEventTime < ReceiverCooldown) return;
    lastAcceptedEventTime = Time.time;
    Debug.Log($"Diagnostic value: {value}");
}

// Or throttle on sender side
private float lastSendTime;
private const float SEND_INTERVAL = 0.1f;

public void SendIfReady(float value)
{
    if (Time.time - lastSendTime < SEND_INTERVAL) return;
    lastSendTime = Time.time;
    SendCustomNetworkEvent(NetworkEventTarget.All, nameof(_HighFrequencyEvent), value);
}

```

`[NetworkCallable(N)]` paces remote sends for one event on one behaviour and queues excess sends on the sender. It is not an aggregate receiver or resource bound across callers. Inspecting the local outgoing queue helps diagnose sender delay, while the receiver-local cooldown above caps aggregate diagnostic execution on each client.

---

## Persistence Issues (SDK 3.7.4+)

### PlayerData Not Loading

**Symptoms:** `TryGet` always returns false, data appears empty

**Causes:**
1. Accessing before `OnPlayerRestored`
2. Key does not exist
3. Wrong player reference

**Solution:**

```csharp

private bool dataReady = false;

public override void OnPlayerRestored(VRCPlayerApi player)
{
    if (!player.isLocal) return;
    dataReady = true;

    // NOW safe to access
    if (PlayerData.TryGetInt(player, "score", out int score))
    {
        Debug.Log($"Loaded score: {score}");
    }
}

public void SaveScore(int score)
{
    if (!dataReady)
    {
        Debug.LogWarning("Data not ready!");
        return;
    }
    PlayerData.SetInt("score", score);
}

```

---

### PlayerData Not Saving

**Symptoms:** Data does not persist across sessions

**Causes:**
1. Expecting to write another player's data (setters always write the local player's data)
2. Exceeding storage limit (100 KB)
3. Key name too long (max 128 characters)

**Solution:**

```csharp

// Setters take no player argument and always write the local player's data.
// There is no API for writing another player's data.
PlayerData.SetInt("score", 100);

// Debug storage usage (bytes; call Networking.RequestStorageUsageUpdate() to refresh)
int used = Networking.GetPlayerDataStorageUsage(Networking.LocalPlayer);
Debug.Log($"PlayerData usage: {used} / {Networking.GetPlayerDataStorageLimit()} bytes");

```

---

### OnPlayerRestored Not Firing

**Symptoms:** Event is not called, data does not load

**Causes:**
1. Script not present in scene at load time
2. Player data is corrupted

**Solution:**
1. Ensure the script is active in the scene hierarchy
2. Do not treat an empty save as the cause: `OnPlayerRestored` still fires when the player has no saved data. A new instance does not give an empty save, because persistence is shared across instances of the world

PlayerData needs no component. `VRC Enable Persistence` only applies to PlayerObject data.

---

## Dynamics Issues (SDK 3.10.0+)

### OnContactEnter Not Firing

**Symptoms:** Contact events not triggering at all

**Causes:**
1. UdonBehaviour not on the same GameObject as the Contact Receiver
2. Content types do not match
3. Allow Self/Allow Others is disabled

**Checklist:**
1. Ensure VRC Contact Receiver and UdonBehaviour are on the same GameObject
2. Verify Sender's content types match Receiver's allowed types
3. Check Allow Self/Allow Others settings (applies to avatar contacts only)

```csharp

// Verify receiver is on this GameObject
void Start()
{
    VRCContactReceiver receiver = GetComponent<VRCContactReceiver>();
    if (receiver == null)
    {
        Debug.LogError("No VRCContactReceiver on this GameObject!");
    }
}

```

---

### Contact Events Firing Too Frequently

**Symptoms:** OnContactEnter called repeatedly, log spam

**Causes:**
1. Multiple colliders on the Sender
2. Contacts rapidly entering and exiting
3. No debounce logic

**Solution:**

```csharp

private float lastContactTime;
private const float DEBOUNCE = 0.1f;

public override void OnContactEnter(ContactEnterInfo info)
{
    if (Time.time - lastContactTime < DEBOUNCE) return;
    lastContactTime = Time.time;

    // Handle contact
}

```

---

### PhysBone Grab Not Working

**Symptoms:** Cannot grab PhysBone, events do not fire

**Causes:**
1. Grabbing is disabled on VRC Phys Bone component
2. Player's hand is too far from grab point
3. Grab radius is too small

**Solution:**
1. Verify "Allow Grabbing" on VRC Phys Bone
2. Increase "Grab Movement" value
3. Test grab radius with different values

---

### Contact/PhysBone Player Is Null

**Symptoms:** a contact proxy `player` is null when accessed

**Cause:** Contact can come from a world object or item, not only from an avatar. Contact event data uses `contactSender` / `contactReceiver` proxy objects; check proxy `isValid` and `usage` before reading `player`.

**Solution:**

```csharp

public override void OnContactEnter(ContactEnterInfo info)
{
    ContactSenderProxy sender = info.contactSender;
    if (!sender.isValid) return;

    if (sender.usage == DynamicsUsage.Avatar && sender.player != null && sender.player.IsValid())
    {
        Debug.Log($"Contact from: {sender.player.displayName}");
    }
    else if (sender.usage == DynamicsUsage.World)
    {
        Debug.Log("Contact from world object");
    }

    Debug.Log($"Contact point: {info.contactPoint}, matching tags: {info.matchingTags.Length}");
}

```

---

## VRCStation + Trigger Detection Issues

When a player sits in a VRCStation, the **PlayerLocal (Layer 10) capsule collider is effectively disabled**. This causes `OnPlayerTriggerEnter`, `OnPlayerTriggerExit`, and `OnPlayerTriggerStay` to **not fire** for seated players.

This is a [known long-standing issue](https://vrchat.canny.io/sdk-bug-reports/p/playerlocal-collision-should-remain-on-players-in-stations) (unresolved as of SDK 3.10.3).

**Remote-player collider (client 2026.4.1)**: the [SDK 3.10.6 release notes](https://creators.vrchat.com/releases/release-3-10-6/) state that client 2026.4.1 adjusts the collider shape on remote players to match the local player's capsule. Re-test trigger zones tuned against the old remote shape with two clients. This repository has not re-measured station or trigger behavior on 2026.4.1, so keep the observations below unchanged until it does.

### Symptoms

| Symptom | Likely Cause |
|---------|-------------|
| Trigger zone works for walking players but not seated | PlayerLocal collider disabled in station |
| OnPlayerTriggerExit fires when player sits down inside zone | Collider state change triggers exit event |
| Area effects don't activate when avatar station moves into zone | Same root cause |

---

### Workaround 1: Immobilize Station + Static Zone Check (Recommended)

For stations with `PlayerMobility = Immobilize`, the seated position is fixed. Compare the station Transform position to the zone Bounds at seating time. No polling is needed.

> **Note:** This script tracks a single seated player. Attach one instance per VRCStation.
> For tracking multiple stations, use the polling approach (Workaround 2) or instantiate
> one script per station.

```csharp

using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class StationZoneCheckStatic : UdonSharpBehaviour
{
    [Header("References")]
    [SerializeField] private Collider zoneCollider;
    [SerializeField] private VRCStation station;

    private bool _isPlayerInZone = false;
    private int _seatedPlayerId = -1;

    public override void OnStationEntered(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;

        _seatedPlayerId = player.playerId;

        Bounds bounds = zoneCollider.bounds;
        // VRCStation inherits Component; explicit cast needed for UdonSharp .transform access
        Vector3 stationPosition = ((Component)station).transform.position;

        if (bounds.Contains(stationPosition))
        {
            _isPlayerInZone = true;
            OnPlayerEnteredZone(player);
        }
    }

    public override void OnStationExited(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;

        if (_isPlayerInZone)
        {
            _isPlayerInZone = false;
            OnPlayerExitedZone(player);
        }
        _seatedPlayerId = -1;
    }

    public override void OnPlayerLeft(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;

        // OnStationExited may NOT fire when a seated player leaves
        if (player.playerId == _seatedPlayerId)
        {
            if (_isPlayerInZone)
            {
                _isPlayerInZone = false;
            }
            _seatedPlayerId = -1;
        }
    }

    private void OnPlayerEnteredZone(VRCPlayerApi player)
    {
        Debug.Log($"[StationZoneCheck] {player.displayName} entered zone (seated)");
    }

    private void OnPlayerExitedZone(VRCPlayerApi player)
    {
        Debug.Log($"[StationZoneCheck] {player.displayName} exited zone (unseated)");
    }
}

```

---

### Workaround 2: Position Polling for Mobile Stations

For stations that can move (avatar stations, moving platforms), poll seated player positions periodically. This approach checks every 0.5 seconds instead of every frame to reduce overhead.

```csharp

using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class StationZoneCheckPolling : UdonSharpBehaviour
{
    [Header("References")]
    [SerializeField] private Collider zoneCollider;

    [Header("Settings")]
    [SerializeField] private int maxTrackedPlayers = 40;
    [SerializeField] private float pollInterval = 0.5f;

    private int[] _seatedPlayerIds;
    private bool[] _isInZone;
    private int _seatedCount = 0;
    private float _lastPollTime = 0f;

    void Start()
    {
        _seatedPlayerIds = new int[maxTrackedPlayers];
        _isInZone = new bool[maxTrackedPlayers];
    }

    public override void OnStationEntered(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;
        if (_seatedCount >= maxTrackedPlayers) return;

        // Avoid duplicates
        for (int i = 0; i < _seatedCount; i++)
        {
            if (_seatedPlayerIds[i] == player.playerId) return;
        }

        _seatedPlayerIds[_seatedCount] = player.playerId;
        _isInZone[_seatedCount] = false;
        _seatedCount++;
    }

    public override void OnStationExited(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;
        RemoveSeatedPlayer(player.playerId, player);
    }

    public override void OnPlayerLeft(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;
        RemoveSeatedPlayer(player.playerId, null);
    }

    private void RemoveSeatedPlayer(int playerId, VRCPlayerApi player)
    {
        for (int i = 0; i < _seatedCount; i++)
        {
            if (_seatedPlayerIds[i] == playerId)
            {
                if (_isInZone[i])
                {
                    _isInZone[i] = false;
                    if (Utilities.IsValid(player))
                    {
                        OnPlayerExitedZone(player);
                    }
                }

                // Swap with last element
                _seatedCount--;
                _seatedPlayerIds[i] = _seatedPlayerIds[_seatedCount];
                _isInZone[i] = _isInZone[_seatedCount];
                return;
            }
        }
    }

    void Update()
    {
        if (_seatedCount == 0) return;
        if (Time.time - _lastPollTime < pollInterval) return;
        _lastPollTime = Time.time;

        Bounds bounds = zoneCollider.bounds;

        for (int i = 0; i < _seatedCount; i++)
        {
            VRCPlayerApi player = VRCPlayerApi.GetPlayerById(_seatedPlayerIds[i]);
            if (!Utilities.IsValid(player))
            {
                // Player left without event — clean up
                _seatedCount--;
                _seatedPlayerIds[i] = _seatedPlayerIds[_seatedCount];
                _isInZone[i] = _isInZone[_seatedCount];
                i--;
                continue;
            }

            bool currentlyInZone = bounds.Contains(player.GetPosition());

            if (currentlyInZone && !_isInZone[i])
            {
                _isInZone[i] = true;
                OnPlayerEnteredZone(player);
            }
            else if (!currentlyInZone && _isInZone[i])
            {
                _isInZone[i] = false;
                OnPlayerExitedZone(player);
            }
        }
    }

    private void OnPlayerEnteredZone(VRCPlayerApi player)
    {
        Debug.Log($"[StationZonePoll] {player.displayName} entered zone");
    }

    private void OnPlayerExitedZone(VRCPlayerApi player)
    {
        Debug.Log($"[StationZonePoll] {player.displayName} exited zone");
    }
}

```

---

### Workaround 3: Follow-Target Collider

When neither static bounds check nor position polling is suitable — e.g., avatar stations on moving platforms where the zone itself also moves, or when you need standard Unity trigger events (`OnTriggerEnter`/`OnTriggerExit`) rather than manual polling.

**Concept:** Spawn or enable a hidden GameObject with a trigger collider that follows the seated player's position every frame. This "proxy collider" enters trigger zones on behalf of the seated player, restoring normal trigger-based detection.

> **Note:** This script manages a single seated player. Attach one instance per VRCStation.
> The trigger zone's own UdonBehaviour receives standard `OnTriggerEnter`/`OnTriggerExit`
> from the proxy collider.

```csharp

using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

/// <summary>
/// Enables a hidden trigger collider that follows the seated player every frame.
/// The proxy enters trigger zones on behalf of the player, restoring normal
/// OnTriggerEnter / OnTriggerExit detection while the player is seated.
///
/// Setup:
///   1. Create a child GameObject with a trigger Collider (e.g., SphereCollider).
///   2. Place that collider on a layer that interacts with your trigger zone layer
///      (avoid PlayerLocal — it is disabled during station use).
///   3. Assign the child's Collider to followCollider in the Inspector.
///   4. Disable the child GameObject by default (the script enables it on seat).
/// </summary>
[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class PlayerFollowCollider : UdonSharpBehaviour
{
    [Header("References")]
    [Tooltip("Trigger collider on a child GameObject (disabled by default).")]
    [SerializeField] private Collider followCollider;

    private VRCPlayerApi _trackedPlayer;
    private bool _isTracking = false;

    public override void OnStationEntered(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;

        _trackedPlayer = player;
        _isTracking = true;

        // Place at current position before enabling to avoid a frame of stale position
        followCollider.transform.position = player.GetPosition();
        followCollider.gameObject.SetActive(true);
    }

    public override void OnStationExited(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;

        StopTracking();
    }

    public override void OnPlayerLeft(VRCPlayerApi player)
    {
        if (!Utilities.IsValid(player)) return;

        // OnStationExited may NOT fire when a seated player leaves the instance
        if (_isTracking && _trackedPlayer.playerId == player.playerId)
        {
            StopTracking();
        }
    }

    void Update()
    {
        if (!_isTracking) return;

        if (!Utilities.IsValid(_trackedPlayer))
        {
            // Player reference became invalid — clean up
            StopTracking();
            return;
        }

        followCollider.transform.position = _trackedPlayer.GetPosition();
    }

    private void StopTracking()
    {
        _isTracking = false;
        _trackedPlayer = null;
        followCollider.gameObject.SetActive(false);
    }
}

```

**Key considerations:**
- The follow collider **must not** be on the PlayerLocal layer (Layer 10) — that layer is disabled for seated players. Use a dedicated interaction layer.
- Always validate with `Utilities.IsValid()` before accessing player data.
- Performance: one moving collider per seated player is lightweight compared to polling multiple players against bounds.
- Cleanup on `OnPlayerLeft` is essential — `OnStationExited` is not guaranteed when a player disconnects.
- The trigger zone's UdonBehaviour receives standard `OnTriggerEnter`/`OnTriggerExit` from the proxy collider, so existing trigger logic works without modification.

---

### OnPlayerLeft Failsafe (Important)

`OnStationExited` may **not fire** when a seated player leaves the instance. Always pair station tracking with `OnPlayerLeft` cleanup to prevent stale data.

```csharp

public override void OnPlayerLeft(VRCPlayerApi player)
{
    if (!Utilities.IsValid(player)) return;

    // Clean up any station-related state for this player
    if (player.playerId == _seatedPlayerId)
    {
        _seatedPlayerId = -1;
        _isPlayerInZone = false;
    }
}

```

---

### Station Disable Behavior

| Action | Effect |
|--------|--------|
| Disable the station's **Collider** | Prevents new players from sitting, but does **not** eject seated players |
| Disable the station's **GameObject** | Force ejects the seated player (`station.gameObject.SetActive(false)`) |
| Call `station.ExitStation(player)` | Only works for the **local player** (`Networking.LocalPlayer`) |

---

### See Also

- [events.md — OnStationEntered/OnStationExited](events.md#station-events) — Station event signatures and usage
- [patterns-core.md — Trigger Zone Detection](patterns-core.md#trigger-zone) — Standard trigger zone pattern for walking players

---

## Editor Issues

### UdonSharpBehaviour Displays as UdonBehaviour in Inspector

**Cause:** Proxy system not properly synchronized.

**Solution:**

1. **Reimport the script:**
   - Right-click the `.cs` file -> Reimport

2. **Force sync:**
   - Click the UdonBehaviour component
   - Three-dot menu -> "Refresh UdonSharp Component"

3. **Restart Unity if unresolved**

---

### Changes Not Saved on Prefab

**Cause:** Editor code assigned a field on a prefab instance directly without recording the change as a prefab override. In UdonSharp 1.x the C# component is the saved data, so this is the same rule as for any Unity component.

**Solution:**

```csharp

#if UNITY_EDITOR && !COMPILER_UDONSHARP
// Direct assignment from editor code
Undo.RecordObject(behaviour, "Change value");
behaviour.speed = 10f;
PrefabUtility.RecordPrefabInstancePropertyModifications(behaviour);
#endif

```

Editing through `SerializedObject` / `SerializedProperty` records the override automatically. Do not add `UdonSharpEditorUtility.CopyProxyToUdon()`; in Edit Mode it only adds a duplicate copy to the scene file (see [editor-scripting.md](editor-scripting.md#editing-in-edit-mode)).

### Runtime-only public field keeps an Inspector value

**Cause:** `[HideInInspector] public` hides a field but still allows Unity to serialize it. That is correct for Editor-time DI, baking, or autowiring that must persist into a Scene/Prefab, but it is the wrong declaration for temporary runtime state.

**Solution:** Use `[System.NonSerialized] public` when another UdonBehaviour fills or reads the field at runtime. This is the correct declaration for runtime-only public state. If the field is set with `SetProgramVariable`, keep it public and keep the exact string name in sync; the attribute controls Unity serialization, not runtime accessibility.

```csharp
// Editor-time value: deliberately persisted while hidden from the Inspector.
[HideInInspector] public GameObject bakedTarget; // Explain the persistence reason.

// Runtime-only value: assigned by another behaviour before its callback.
[System.NonSerialized] public int selectedIndex = -1;
```

---

### "The associated script cannot be loaded"

**Symptoms:**
- Inspector shows "The associated script cannot be loaded" on UdonBehaviour
- UdonBehaviour component shows no linked program
- Script compiles in IDE but doesn't run as Udon in Unity

**Causes:**
1. Script has compile errors
2. Script GUID mismatch (meta file conflict)
3. **UdonSharpProgramAsset (`.asset`) is missing** — most common when scripts are created by AI or outside Unity's "Create > U# Script" menu

**Solution:**
1. Fix all compile errors first
2. Check the Console for detailed error messages
3. Remove the UdonBehaviour and re-add the UdonSharpBehaviour
4. **If the `.asset` file is missing**: Install `UdonSharpProgramAssetAutoGenerator.cs` (from `assets/templates/UdonSharpProgramAssetAutoGenerator.cs`, or obtain the implementation from `references/editor-scripting.md`) into your `Assets/Editor/` folder
5. Reimport each affected `.cs` file (right-click -> Reimport, or make a trivial edit and save) to trigger domain reload and auto-generation
6. Confirm the matching `.asset` file is created, then re-add the component if needed. See [Editor Scripting Reference: UdonSharpProgramAsset Auto-Generation](editor-scripting.md#udonsharpprogramasset-auto-generation) for details

> **Note**: The auto-generator skips scripts that have compile errors, are `abstract`, do not inherit from `UdonSharpBehaviour`, or already have a registered `.asset`. If the `.asset` is still not generated after reimport, check the Console for error messages.

> **Prevention**: When creating new `.cs` files, the auto-generator MUST be installed proactively — not after breakage. See Rule 8 in `rules/udonsharp-constraints.md` for the mandatory check-install-notify procedure.

---

### UdonBehaviour with Empty Program Source (Silent No-Op)

**Symptoms:**

- `UdonBehaviour` component is attached to the GameObject
- The corresponding `UdonSharpProgramAsset` (`.asset`) exists in the project
- The `.cs` script compiles without errors
- Yet **no Udon events fire** — `Start()`, `Interact()`, `OnPlayerJoined()`, etc. never run
- No errors, no warnings, no log output

**Cause:**

The `UdonBehaviour.programSource` field is empty. Without this reference, the component has nothing to execute. Unity treats it as a valid component (no missing-script warning), so the failure is invisible until you notice the script does not run.

This commonly happens when AI agents automate Unity setup (Unity MCP servers, custom editor scripts, prefab manipulation tools) and add `UdonBehaviour` components directly without going through `AddUdonSharpComponent`.

**Distinction from "The associated script cannot be loaded":**

- That error fires when the `.asset` is missing entirely (Rule 8 violation)
- This silent no-op fires when the `.asset` exists but is not assigned to `programSource` (Rule 9 violation)

**Diagnosis:**

1. Select the GameObject in the Hierarchy
2. Inspect the `UdonBehaviour` component
3. Check the **Program Source** field — if it shows `None (Abstract Udon Program Asset)`, this is the cause

**Solution:**

Prefer the UdonSharp helper that wires `programSource` automatically:

```csharp

#if UNITY_EDITOR && !COMPILER_UDONSHARP
using UdonSharpEditor;

    // Creates UdonBehaviour AND sets programSource in one call
    MyScript script = gameObject.AddUdonSharpComponent<MyScript>();
#endif

```

If the `UdonBehaviour` was created without `AddUdonSharpComponent`, assign manually:

```csharp

#if UNITY_EDITOR && !COMPILER_UDONSHARP
using UnityEditor;

    UdonBehaviour ub = gameObject.GetComponent<UdonBehaviour>();
    UdonSharpProgramAsset programAsset =
        AssetDatabase.LoadAssetAtPath<UdonSharpProgramAsset>(
            "Assets/Path/MyScript.asset");
    Undo.RecordObject(ub, "Assign UdonSharpProgramAsset");
    ub.programSource = programAsset;
    EditorUtility.SetDirty(ub);
#endif

```

Or, in the Inspector, drag the `.asset` from the Project window into the `Program Source` slot.

**Prevention:**

When automating UdonBehaviour creation, verify `programSource` is set as a post-step. See [Rule 9 in `rules/udonsharp-constraints.md`](../rules/udonsharp-constraints.md#9-udonbehaviour-component-wiring) for the verification procedure.

---

## Performance Issues

### FPS Drop from Many UdonBehaviours

**Checklist:**

1. **Disable Update() when not needed:**

```csharp

// Don't do this
void Update()
{
    if (!isActive) return;
    // Processing
}

// Do this instead
public void _Activate()
{
    enabled = true;
}

public void _Deactivate()
{
    enabled = false;
}

void Update()
{
    // Only runs when enabled
}

```

2. **Reduce cross-script calls:**

```csharp

// Cross-script calls have ~1.5x overhead
// Use partial classes for large scripts instead

```

3. **Cache component references:**

```csharp

// Wrong - GetComponent every frame
void Update()
{
    GetComponent<Renderer>().material.color = newColor;
}

// Correct - Cache in Start()
private Renderer _renderer;

void Start()
{
    _renderer = GetComponent<Renderer>();
}

void Update()
{
    _renderer.material.color = newColor;
}

```

4. **Use spatial partitioning:**
   - Only process objects near players
   - Use trigger zones to activate/deactivate

---

### Network Bandwidth Exceeded

**Symptoms:**
- "Network rate limited" warnings
- Sync delays for all players

**Solution:**

1. **Reduce sync frequency:**

```csharp

// Don't sync every frame
private float _lastSyncTime;
private const float SYNC_INTERVAL = 0.1f; // 10 times per second

void Update()
{
    if (Time.time - _lastSyncTime > SYNC_INTERVAL)
    {
        RequestSerialization();
        _lastSyncTime = Time.time;
    }
}

```

2. **Use smaller data types:**

```csharp

// byte = 1 byte, int = 4 bytes
[UdonSynced] private byte smallValue; // 0-255 range

// short = 2 bytes
[UdonSynced] private short mediumValue; // -32768 to 32767

```

3. **Use Continuous sync mode for smoothly changing values:**

```csharp

[UdonBehaviourSyncMode(BehaviourSyncMode.Continuous)]
public class SmoothSync : UdonSharpBehaviour
{
    [UdonSynced(UdonSyncMode.Smooth)] // Interpolated locally
    private Vector3 position;
}

```

---

## Common Pitfalls

### Start() Not Called on Inactive Objects

**Symptoms:**
- Gimmick is placed in an inactive state
- `NullReferenceException` occurs after activation or when a method is called externally before `Start()` runs
- "Should work but doesn't" situation on conditionally shown or pooled objects

**Cause & Solution:**
Unity does not invoke `Start()` on inactive GameObjects. Move setup into an idempotent `Initialize()` method guarded by a `_initialized` flag, and call it from `OnEnable()`, `Start()`, and any public entry point that can be invoked before activation. For the full broken vs. fixed code examples and the defensive initialization pattern, see [patterns-core.md §Initialization Patterns](patterns-core.md#initialization-patterns) (and [Solution: Separate Initialize Method](patterns-core.md#solution-separate-initialize-method)).

**Situations where this occurs:**
- Gimmicks placed inactive for performance optimization
- Conditionally displayed UI or objects
- Pooled objects (Object Pooling)
- Gimmicks activated by triggers

---

### Field Initializers Not Working

**Problem:**

```csharp

// This doesn't work as expected
public int maxHealth = 100; // Serialized value from Inspector wins

```

**Solution:**

An Editor-evaluated field initializer produces the default value stored with the compiled Udon program. A value already serialized on a scene or prefab instance can override that default; this does not mean the initializer expression ran in Udon runtime. A `Random.Range` call in an initializer is evaluated in the Editor and stored as a baked default, not runtime randomness.

```csharp

// Use Start() or explicit initialization
private int _maxHealth;

void Start()
{
    if (_maxHealth == 0)
    {
        _maxHealth = 100;
    }
}

```

Use an initializer for pure initial value generation when the final field type and value are supported by Udon. LINQ, lambdas, and a same-behaviour static helper using `List<T>` are allowed only in that Editor-side evaluation. If the value depends on `Networking.LocalPlayer`, a scene reference, or other runtime state, assign it in `Start()` or lazy initialization instead. Constructors and field initializers can run on a loading thread, so they must not call main-thread-only Unity APIs such as `FindObjectsByType`.

For runtime randomness, do not write `private int seed = Random.Range(0, 100);` as a
field initializer. Use `Start()` or a lazy-init guard only for local or per-client
randomness. For shared per-object or per-session seed/state, the owner generates
it and stores it in a `[UdonSynced]` field; with Manual sync, establish ownership
before writing and then call `RequestSerialization()`. Receivers may apply derived
state in `OnDeserialization()` when needed, but that callback is not required for
the field synchronization itself, and late joiners receive the current synced state.

The validator reports `List<T>`, LINQ, and lambdas as warnings in both initializer and Udon runtime code because it intentionally does not parse execution context or call graphs. Verify the context: the same feature or helper still fails when called from `Start()`, `Interact()`, or another Udon runtime path.

---

### GetComponent Returns Proxy Instead of UdonSharpBehaviour

**Problem (SDK 3.7 and older):**

```csharp

// Older SDKs could return a proxy/incorrect type for UdonSharpBehaviour subclasses
var myScript = other.GetComponent<MyScript>();

```

On SDK 3.8+, `GetComponent<MyScript>()` works for `UdonSharpBehaviour` subclasses (including inherited types — see [sdk-migration.md](sdk-migration.md)). Fetching `UdonBehaviour` itself returns the first `UdonBehaviour` regardless of program type.

**Solution (Runtime, pre-SDK 3.8):**

```csharp

// Fetch by your script type, then cast through object
var myScript = (MyScript)(object)other.GetComponent(typeof(MyScript));

```

**Solution (Editor):** Use `GetComponent<MyScript>()` directly. The 0.x lookup extensions are obsolete in UdonSharp 1.x and only wrap `GetComponent` (see [editor-scripting.md](editor-scripting.md#obsolete-0x-apis)).

---

### Struct Modifications Not Persisting

**Problem:**

```csharp

transform.position.x = 5; // Doesn't work!

```

**Solution:**

```csharp

// Assign full struct
Vector3 pos = transform.position;
pos.x = 5;
transform.position = pos;

```

---

### Cannot Cancel SendCustomEventDelayedSeconds

**Problem:** No built-in way to cancel delayed events.

**Solution:**

```csharp

private bool _shouldExecute = true;

public void _ScheduleAction()
{
    _shouldExecute = true;
    SendCustomEventDelayedSeconds(nameof(_DelayedAction), 5f);
}

public void _CancelAction()
{
    _shouldExecute = false;
}

public void _DelayedAction()
{
    if (!_shouldExecute) return;
    // Do action
}

```

---

### VRCPlayerApi Becomes Invalid

**Problem:** Holding a `VRCPlayerApi` reference, but the player has left.

**Solution:**

```csharp

// Wrong - Storing reference
private VRCPlayerApi _targetPlayer;

// Correct - Store ID, get player when needed
private int _targetPlayerId = -1;

public void SetTarget(VRCPlayerApi player)
{
    _targetPlayerId = player.playerId;
}

public VRCPlayerApi _GetTarget()
{
    if (_targetPlayerId < 0) return null;

    VRCPlayerApi player = VRCPlayerApi.GetPlayerById(_targetPlayerId);
    if (player == null || !player.IsValid())
    {
        _targetPlayerId = -1;
        return null;
    }
    return player;
}

```

---

## Debugging Techniques

### Logging Best Practices

```csharp

// Use consistent format
private void Log(string message)
{
    Debug.Log($"[{GetType().Name}:{gameObject.name}] {message}");
}

// Conditional logging
[SerializeField] private bool _debugMode = false;

private void LogDebug(string message)
{
    if (_debugMode)
    {
        Debug.Log($"[DEBUG:{gameObject.name}] {message}");
    }
}

```

### State Visualization

```csharp

// Show state in world using TextMeshPro
public TextMeshProUGUI debugText;

void Update()
{
    if (debugText != null)
    {
        debugText.text = $"State: {_currentState}\n" +
                        $"Owner: {Networking.GetOwner(gameObject)?.displayName}\n" +
                        $"IsLocal: {Networking.IsOwner(gameObject)}";
    }
}

```

### Network Debugging

```csharp

public override void OnPreSerialization()
{
    LogDebug($"Sending: value={_syncedValue}");
}

public override void OnDeserialization()
{
    LogDebug($"Received: value={_syncedValue}");
}

public override void OnOwnershipTransferred(VRCPlayerApi player)
{
    LogDebug($"Ownership -> {player.displayName}");
}

```

---

## Quick Reference: Error -> Solution

| Error | Quick fix |
|-------|-----------|
| "does not support X" | Check constraints.md for alternative |
| NullReferenceException | Add null checks, validate Inspector refs |
| Method not found | Make method public, remove parameters |
| Variables not syncing | SetOwner -> change -> RequestSerialization |
| FieldChangeCallback silent | Use property setter locally, check nameof() |
| Heap out of memory | Reuse arrays, avoid string concat in loops |
| Proxy issues | Reimport script, refresh component |
| Low FPS | Disable unused Update(), cache components |
| **NetworkCallable not working** | Add `using VRC.SDK3.UdonNetworkCalling;`, add `[NetworkCallable]`, make public |
| **PlayerData empty** | Wait for `OnPlayerRestored` first |
| **OnContactEnter not firing** | UdonBehaviour must be on same GameObject |
| **Contact player is null** | Check `contactSender.isValid`, then `contactSender.usage` before accessing `contactSender.player` |
| **Trigger not firing for seated players** | PlayerLocal collider disabled in station — use position check workaround |
| **.asset missing / script not loaded** | Install auto-generator in `Assets/Editor/`, then reimport the affected `.cs` |
| **UdonBehaviour silently does nothing** | Check `Program Source` slot — likely empty; assign `.asset` or use `AddUdonSharpComponent` |
| **Extern call succeeds but its `out` result is zeroed (e.g. `Raycast` `true`, `hit.collider` `null`)** | Receive `out` in a local variable and assign non-plain later arguments to locals first — see [constraints.md](constraints.md#extern-calls-with-outref-arguments) |
| **Synced variables stay at initial values despite `OnPostSerialization` `success=True`** | Certain synced-field layouts silently fail to arrive on non-owners and late joiners; adding a synced empty array or string fixed tested layouts (not verified on all layouts—verify on a second client) — see [networking.md](networking.md#synced-variables-can-silently-fail-to-arrive) |
| **Sender disconnected (Photon code 104, `"Unusual client behaviour"`) on parameterized `[NetworkCallable]` to PlayerObject** | Keep PlayerObject behaviours receiving parameterized events at network ID 9799 or lower (for published worlds with persistence, check saved-data mappings before changing existing IDs) — see [networking.md](networking.md#parameterized-network-events-to-playerobjects-with-network-id-9800-or-higher) and [persistence.md](persistence.md#common-mistakes) |
| **Non-owner `VRCObjectSync` resets `isKinematic` / `useGravity` to `false` after enable or join** | Can be overwritten ~3 frames after enable before first sync; re-apply after a delay on non-owners — see [components.md](../../unity-vrc-world-sdk-3/references/components.md#non-owner-iskinematic-and-usegravity-overwrite-before-first-sync) |

---

## Resources

See [Official Resources](../SKILL.md#official-resources) in `SKILL.md` for official VRChat Creator Docs, UdonSharp Docs, VRChat Forums, Canny, and `vrchat-community` GitHub repositories. For UdonSharp-specific bug tracking, see [UdonSharp GitHub Issues](https://github.com/vrchat-community/UdonSharp/issues).

---

## Investigation Steps for Unknown Errors

For errors not covered in this document, follow these investigation steps:

### Step 1: Search Official Docs (WebSearch)

```yaml

WebSearch: "error message or keyword site:creators.vrchat.com"

```

### Step 2: Search VRChat Forums (WebSearch)

```yaml

WebSearch:
  query: "error message site:ask.vrchat.com"
  allowed_domains: ["ask.vrchat.com"]

```

Look for solutions from community members who encountered the same issue.

### Step 3: Search Canny (Known Bugs)

```yaml

WebSearch:
  query: "error message site:feedback.vrchat.com"
  allowed_domains: ["feedback.vrchat.com"]

```

Check whether VRChat officially recognizes the bug and if workarounds exist.

### Step 4: Search GitHub Issues

```yaml

WebSearch:
  query: "error message site:github.com/vrchat-community/UdonSharp"
  allowed_domains: ["github.com"]

```

Check for UdonSharp-specific bugs and fix status.

## See Also

- [constraints.md](constraints.md) - Supported and unsupported C# features — the root cause of many compile errors
- [networking.md](networking.md) - Ownership patterns and sync troubleshooting reference

### Search Tips

| Technique | Example |
|------------|-----|
| Exact match | `"The type or namespace could not be found"` |
| SDK version filter | `SDK 3.10 error` |
| Resolved filter | `solved` or check Canny status |
| Date filter | Prioritize latest info (old solutions may not work) |
