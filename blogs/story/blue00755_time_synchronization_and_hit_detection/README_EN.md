# Time Synchronization and Hit Detection in Multiplayer Games

## 1. Two Clouds over FPS Games

Your crosshair is clearly on the enemy, yet the shot deals no damage — the phenomenon players call “bullet swallowing.” Or, from your point of view, you have already ducked back behind cover, yet you are killed through the wall.

Neither of these is a bug, neither is cheating, and neither can be reduced to “your connection is bad.” Both come from two mechanisms: **state synchronization** and the **server tick**. One determines **where** the enemy you see actually is; the other determines **at what instant** the server considers your shot a hit.

## 2. Discretizing Time: Ticks

In a computer, floating-point numbers are discrete values with finite precision, so continuous differential equations cannot be solved directly, and therefore a server cannot run physical simulation continuously. Instead it uses methods such as finite differences and finite elements to take sampling points in continuous time and records a state snapshot at a fixed frequency; that frequency is the tick. 64 tick means 64 times per second, once every 15.6 milliseconds.

**Hit detection only happens at these recorded instants.** Whatever happens between two ticks, the server has no idea.

Hence the following situation: assume the target is standing still. If the bullet travels fast enough to pass through the target model between two ticks, the shot is judged a miss.

![Position change between two ticks](img/tick-gap.png)

Sharp readers may notice that raising the tick rate improves temporal precision and reduces the chance of misjudgment. But cost and hardware set the limits: doubling the tick rate halves the error, yet it also doubles the number of recorded state points, so memory use and cost rise accordingly. Raising the tick rate indefinitely is therefore not a way out.

## 3. State Synchronization

To keep the picture consistent and the game fair — so that everyone sees the same world — only the server may do the authoritative computation: clients upload their input, the server computes the result and sends it back. This round trip inevitably introduces latency.

![State synchronization](img/state-sync-en.png)

How does state synchronization cause latency? The first source is the network: assume 30 milliseconds one way, which gives a 60-millisecond round trip. The second comes from rendering: to avoid visible jitter, the client interpolates between the two neighbouring snapshots, which pushes the picture another two frames back — about 31 milliseconds at 64 tick.

Add the two together, and the opponent you see is about 61 milliseconds behind their true position on the server. Converted to distance: 8 m/s × 0.061 s ≈ 0.49 m, while one body width is roughly 0.5 m.

That means **the opponent on your screen is nearly a whole body away from where the server says they are.**

So why not simply wait for the server before moving? Because then the picture would stall on every key press. Instead, input takes effect locally first — the picture moves — and only afterwards does the client accept corrections. This is **client-side prediction**. It is a necessary optimization for a playable game, but it has two consequences. First, the world you see drifts from the world the server judges. Second, when corrections arrive more often than you expect, damage outcomes stop matching your expectations.

## 4. Compensation Mechanisms

### Sub-tick

Sub-tick is the approach Counter-Strike 2 uses. Under a fixed tick interval, every action is snapped to the nearest grid point; sub-tick makes use of the space inside the grid as well. The client timestamps its input when it sends it, the server computes according to that timestamp, and whenever it needs a target position it interpolates between two neighbouring snapshots. Put simply, it reconstructs the full physical process from the discrete points available. What it improves is not the tick rate but the sampling precision: it solves the problem of an action being snapped to a neighbouring grid point, and that in turn reduces bullet swallowing.

![Sub-tick](img/subtick-en.png)

### Lag Compensation (Rewind)

Latency cannot be avoided, but the server can rewind time to offset it. The server keeps a history of each player's position; when a shot command arrives, it reads the latency data, rewinds the scene to the moment you fired, retrieves the enemy's position at that instant, and decides whether the shot hit.

![Lag compensation](img/lag-compensation-en.png)

This explains a common confusion: on your client you really have ducked back behind cover, yet at that instant, from other players' point of view, you were still out in the open. Both the server and your opponent see the earlier position.

No compensation mechanism is inherently better than another. Every approach is a trade-off among the shooter's feel, the victim's fairness, and server performance.

## References

1. Glenn Fiedler. Networked Physics. Gaffer On Games, 2004.
https://gafferongames.com/post/networked_physics_2004/

2. Valve Developer Community. Source Multiplayer Networking.
https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking

3. pond3r. GGPO: Good Game, Peace Out Rollback Network SDK. GitHub.
https://github.com/pond3r/ggpo
