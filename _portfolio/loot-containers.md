---
title: "Loot Containers with Transparent Odds"
excerpt: "A data-driven reward system with weighted slot rolls, scaling currency rewards, and an in-game odds table calculated by the same code that rolls the loot."
header:
  teaser: /assets/images/loot-containers-teaser.svg
gallery:
  # PLACEHOLDERS: swap both paths for your screenshots, e.g. /assets/images/loot-containers-1.png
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
    text: "Weighted random rolls, reward serialization, odds display"
date: 2026-11-28
---

## Overview

Containers are the main reward in a space-themed idle game I worked on. They come from missions, daily rewards and level-ups, in five tiers from **Basic** to **Quantum**.

Each container has:

- **Guaranteed credits** as a percentage of the player's lifetime earnings
- A fixed number of **independent slots**, from 3 up to 20
- For each slot, a weighted roll for a category, then a weighted roll inside that category

The categories are Nullium, credits, XP, dust, data chips (by rarity), soldiers (by tier) and boosts.

All the numbers live in `ContainerData` resources, so designers can tune the balance in a spreadsheet and copy the weights in without touching any code.


<!-- VIDEO: save your clip as /assets/videos/loot-containers.mp4 and it plays here automatically.
     Until then the placeholder image is shown. -->
<video src="{{ '/assets/videos/loot-containers.mp4' | relative_url }}" poster="{{ '/assets/images/video-placeholder.svg' | relative_url }}" autoplay loop muted playsinline controls style="width:100%;"></video>

## Screenshots

{% include gallery caption="Screenshots coming soon" %}

---

## Scaling Rewards

A flat "+500 credits" is meaningless in an idle game where income grows by orders of magnitude. Currency rewards are a **percentage of lifetime earnings** instead, using a big-number type:

```gdscript
var concrete: Array = [{
    "type": RewardsEntry.RewardTypes.CREDITS,
    "amount": Globals.get_lifetime_total(RewardsEntry.RewardTypes.CREDITS)
            .multiply(container.guaranteed_credits_percent / 100.0).toPlainScientific(),
}]
```

Nullium slots pay a number of *hours* of the player's unboosted Nullium production. A container is worth the same relative amount on day one and on day one hundred.

---

## Weighted Picking

Every roll goes through one small function:

```gdscript
## Picks one index in proportion to its positive weight. Zero weights never win.
## An explicit roll keeps the interval boundaries verifiable without RNG luck.
static func _pick_weighted(weights: Array[float], roll: float) -> int:
    var total: float = 0.0
    for weight: float in weights:
        total += maxf(0.0, weight)
    if total <= 0.0:
        return -1
    var remaining: float = roll * total
    var last_positive: int = -1
    for index: int in weights.size():
        if weights[index] <= 0.0:
            continue
        last_positive = index
        if remaining < weights[index]:
            return index
        remaining -= weights[index]
    return last_positive
```

The random value is passed **in** rather than generated inside. Tests can feed in exact boundary values (0.0, just below a threshold, 1.0) and check the result without relying on luck. Zero-weight entries can never be picked, even at the edges, and invalid weights produce a warning instead of a crash.

---

## Odds Players Can Trust

Each container has an in-game odds table. Instead of copying percentages from the design spreadsheet, where they could go stale, the table is **calculated from the same weights the roll uses**:

```gdscript
static func _odds_row(label: String, per_roll: float, slots: int) -> Dictionary:
    return {"label": label, "per_roll": per_roll, "per_open": 1.0 - pow(1.0 - per_roll, slots)}
```

Each row shows two numbers:

- **Per roll:** the chance for a single slot (a category share times a rarity share)
- **Per open:** the chance of getting it at least once from the whole container

For data chips, the table also shows the chance of each **specific** chip by dividing by the size of the chip pool.

Tiny chances never display as "0%". The formatter switches to significant digits below 1%:

```gdscript
if percent > 0.0 and percent < 1.0:
    decimals = clampi(1 - floori(log(percent) / log(10.0)), 2, 6)
# Snap first: 0.14 * 100 is 14.000000000000002, which String.num shows as "14.0".
```

A 0.01% Legendary chip reads as 0.01%, not 0%. If a designer changes a weight, the in-game odds update automatically.

---

## Roll Once, Grant Later

Rewards are rolled into plain, serializable dictionaries before they're granted:

```text
currency   { type, amount: String }        (big number serialized)
data chip  { type, base_id: String, tier }
soldier    { type, soldier_id: String, tier }
container  { type, container_type: int, amount: int }
boost      { type, boost_id: String, amount: int }
```

Randomness happens in exactly one place. A reward notification rolls its contents when it's created, saves the result, and grants that saved result when the player taps **Collect**. Closing the game, reloading or opening the notification again can never re-roll a better reward.

When several containers are opened at once, the whole batch is rolled against the current lifetime totals before anything is granted, so payouts from early containers can't inflate the later ones.

---

## Challenges

The trickiest part was keeping the design spreadsheet, the code and the in-game odds table in agreement. One spreadsheet column even added up to 110%.

Deriving the odds display from the live roll code, backed by a dedicated container rewards test, means the numbers a player sees are always the numbers the game uses.
