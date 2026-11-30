---
title: "Offline Progress & Time-Budgeted Catch-Up"
excerpt: "One code path for live play and offline time: simulations advance against a trusted clock with a per-frame time budget, so hours of missed progress never freeze the game."
header:
  teaser: /assets/images/offline-progress-teaser.svg
gallery:
  # PLACEHOLDERS: swap both paths for your screenshots, e.g. /assets/images/offline-progress-1.png
  - url: /assets/images/screenshot-placeholder.svg
    image_path: /assets/images/screenshot-placeholder.svg
    alt: "Screenshot coming soon"
  - url: /assets/images/screenshot-placeholder.svg
    image_path: /assets/images/screenshot-placeholder.svg
    alt: "Screenshot coming soon"
sidebar:
  - title: "Engine"
    text: "Godot 4.x"
  - title: "Language"
    text: "GDScript"
  - title: "Role"
    text: "Gameplay programmer"
  - title: "Systems"
    text: "Offline gains, frame-budgeted simulation, trusted time, save safety"
date: 2026-11-29
---

## Overview

This system comes from a space-themed idle game, where a big part of the game happens while the player is away. Two kinds of offline progress need to work:

1. **Resource income** (credits, XP, cosmic dust, Nullium), which accrues at a steady rate
2. **Running fleet missions**, which are full combat simulations that can't just be multiplied out

The goal was for the player to come back and see exactly what would have happened if they had left the game open, without a loading freeze and without a way to cheat by changing the system clock.


<!-- VIDEO: save your clip as /assets/videos/offline-progress.mp4 and it plays here automatically.
     Until then the placeholder image is shown. -->
<video src="{{ '/assets/videos/offline-progress.mp4' | relative_url }}" poster="{{ '/assets/images/video-placeholder.svg' | relative_url }}" autoplay loop muted playsinline controls style="width:100%;"></video>

## Screenshots

{% include gallery caption="Screenshots coming soon" %}

---

## One Driver for Live and Offline

The key decision was **not** to write a separate offline simulation. Each running mission stores only the time it was launched. Every frame, the station manager moves each battle toward "now":

```gdscript
func _process(delta: float) -> void:
    _drive(BUDGET_USEC)   # 4 ms per frame
    ...

func _drive(budget_usec: int) -> void:
    var now: int = ServerTime.now()
    var deadline := Time.get_ticks_usec() + budget_usec
    var focused := get_entry(_focus)
    if not focused.is_empty() and not (focused["battle"] as StationBattle).finished:
        _advance(focused, now, deadline)
    for station_id: String in stations:
        for entry: Dictionary in _state[station_id]["missions"].duplicate():
            if (entry["battle"] as StationBattle).finished:
                continue
            if Time.get_ticks_usec() >= deadline:
                return
            _advance(entry, now, deadline)
```

During live play each battle is about one tick behind, so it advances one tick per second. After eight hours away it's 28,800 ticks behind, and the **same loop** works through them in chunks until the frame's 4 ms budget runs out. It carries on next frame.

The mission the player is looking at is always caught up first, so the screen they're on feels instant while background missions settle over the next few seconds.

```gdscript
func _advance(entry: Dictionary, now: int, deadline_usec: int) -> void:
    var battle: StationBattle = entry["battle"]
    var target: int = now - int(entry["launched_at"])
    if target < battle.tick:
        # The clock went back: carry on from here instead of stalling
        entry["launched_at"] = now - battle.tick
        return
    while battle.tick < target and not battle.finished:
        # A search phase is one countdown, so it goes in one step
        var step: int = battle.search_left if battle.is_searching() else CHUNK_TICKS
        battle.advance(clampi(step, 1, target - battle.tick))
        if deadline_usec > 0 and Time.get_ticks_usec() >= deadline_usec:
            break
```

Search phases are plain countdowns, so they skip in a single step no matter how long they are. Only actual combat costs ticks.

Time-skip boosts reuse the same idea. Instead of simulating anything, `advance_time(seconds)` just moves each mission's launch time back, and the driver catches up naturally.

---

## Trusted Time

Every offline calculation reads time through one helper. It prefers Steam's server clock and only falls back to the system clock when Steam isn't available:

```gdscript
static func now() -> int:
    var steam_time: int = steam_now()
    if steam_time > 0:
        return steam_time
    return int(Time.get_unix_time_from_system())
```

Anything a player could unlock by moving their clock forward, like daily resets, goes through `steam_now()` only. If the clock jumps **backwards**, the driver re-anchors the mission rather than stalling it until the clock catches up.

---

## Resource Income

Steady income is simpler, but has its own trap: temporary boosts. If the game saved the player's *current* income rate while a +1000% boost was active, logging out would pay that boosted rate for hours.

Instead, the game saves the **unboosted** rate per resource, and offline gains are paid from those snapshots, capped by a maximum number of hours that the player can raise through the upgrade tree:

```gdscript
var cap_hours: float = OFFLINE_CAP_HOURS + Achievements.tree_bonus(&"offline_cap_hours")
var hours: float = minf(away_hours, cap_hours)
var minutes: int = mini(time_in_minutes(login_time), int(cap_hours * 60.0))
var credit_earned: Big = saved_credit_gain.multiply(minutes)
```

Experience is added through its setter, so each level gained offline triggers its own reward notification. An unlockable "While You Were Out" upgrade also breaks the total down by continent.

---

## Save Safety

Missions can run for hours, so losing a save is especially painful. The station save is written to a `.tmp` file first and then swapped in, keeping a `.bak` copy of the previous version. A separate backup manager keeps rolling dated snapshots of the whole save folder. Because the game autosaves every second, backups are throttled to at most one every 30 seconds.

Saves carry a version number. Older saves are migrated once, so missions launched before a combat rework still pay out.

---

## Challenges

The tempting approach was a separate "offline formula" that estimates mission results. It would have been faster to write, but the player would see different outcomes depending on whether they kept the game open, and every combat change would have to be made twice.

Sharing one deterministic simulation and one driver meant the real cost was performance. That was solved by keeping combat ticks cheap, skipping search phases in one step, and capping work per frame.
