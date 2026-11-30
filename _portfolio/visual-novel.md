---
title: "Data-Driven Visual Novel System in Godot"
excerpt: "A resource-based story system with linear chapter unlocks, scriptable dialogue commands, in-editor scene preview, and first-watch rewards that can't be farmed."
header:
  teaser: /assets/images/visual-novel-teaser.svg
gallery:
  # PLACEHOLDERS: swap both paths for your screenshots, e.g. /assets/images/visual-novel-1.png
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
    text: "Story progression, dialogue scripting, editor tooling, save data"
date: 2026-11-30
---

## Overview

This is a visual novel layer built into a space-themed idle game. Players unlock stories, play their chapters in order, and get a one-time reward the first time they finish each chapter.

The system was built so **writers never touch code**. A whole story is put together from three resource types and a dialogue script:

```text
StoryData        title, type (Main / Side), ordered chapters
 └─ ChapterData  name, background, characters, dialogue file, first-watch rewards
     └─ CharacterData   name, default sprite, position, flip
```

The `ChapterPlayer` scene reads those resources at runtime and stages the scene: background, character sprites, and a dialogue box running the chapter's script.


<!-- VIDEO: save your clip as /assets/videos/visual-novel.mp4 and it plays here automatically.
     Until then the placeholder image is shown. -->
<video src="{{ '/assets/videos/visual-novel.mp4' | relative_url }}" poster="{{ '/assets/images/video-placeholder.svg' | relative_url }}" autoplay loop muted playsinline controls style="width:100%;"></video>

## Screenshots

{% include gallery caption="Screenshots coming soon" %}

---

## Story Progression

A `StoryManager` autoload scans the stories folder at startup, sorts the stories into Main and Side, and enforces **linear chapter unlocks**. A chapter can only be started if every chapter before it has been finished:

```gdscript
func can_start_chapter(chapter: ChapterData) -> bool:
    if not current_story:
        return false

    var index := current_story.chapters.find(chapter)
    if index == -1:
        return false

    return index <= get_chapters_completed(current_story.id)
```

Progress is stored as a **count of finished chapters** per story. Recording a chapter takes the highest value seen rather than adding one, so replaying chapter 1 can't push progress forward and the final chapter can still be recorded as complete:

```gdscript
func record_chapter(story_id: StringName, chapter_index: int, chapter_count: int) -> bool:
    if chapter_index < 0 or chapter_count <= 0:
        return false
    unlocked[story_id] = true
    var previous: int = get_completed(story_id)
    var next_value: int = clampi(maxi(previous, chapter_index + 1), 0, chapter_count)
    if next_value == previous:
        return false
    progress[story_id] = next_value
    return true
```

---

## Save Data That Survives Content Changes

Stories are content, and content gets renamed, reordered and expanded. Saves are keyed by a **stable id** on each resource, never by file path or array position. Renaming a `.tres` file or moving it to another folder doesn't wipe anyone's progress.

A few related details:

- Stories are sorted by id, not by folder scan order, so the story unlocked by default for new players never changes because a file was renamed.
- Resources with no id are skipped with an error instead of quietly sharing one empty save key.
- Unlocking a story that's already unlocked does nothing, so the default unlock at startup can't reset a loaded save.

The saved progress lives in a small `StoryProgressState` class with no engine dependencies. That made it possible to test headlessly, including round-trips through a real save file and loading saves from **older versions** that didn't have a rewards field yet.

---

## First-Watch Rewards

Each chapter can pay out a reward the first time it's finished, using the same reward entries as the game's loot containers: currency, data chips, soldiers, containers or boosts.

Rewards are tracked **per chapter id**, not per story, so replaying, reordering chapters or skipping can never pay twice:

```gdscript
func claim_chapter_rewards(chapter: ChapterData) -> Array:
    if chapter == null or chapter.first_watch_rewards.is_empty():
        return []
    ...
    if not _state.mark_chapter_rewarded(chapter.id):
        return []

    var summary: Array = RewardGranter.grant_rewards(
            RewardGranter.roll_entries(chapter.first_watch_rewards))
    # One save covers the granted items and the flag that stops a second payout.
    Globals.save_globals_data()
    return summary
```

The items and the "already paid" flag are written in **the same save**, so they can't get out of step with each other.

Skipping a chapter still pays its reward. Players who aren't interested in the writing aren't punished for it.

---

## Scriptable Dialogue Commands

Dialogue is written in `.dialogue` files using the Dialogue Manager addon. The chapter player passes **itself** to the dialogue runner as a game state, so any public method on it becomes a command writers can call from a script line:

```text
~ start

Blue Guy: Are you coming?
do background("res://assets/backgrounds/night.png")
do sprite("Blue Guy", "res://sprites/blue_guy/angry.png")
do shake(20.0, 0.5)
Blue Guy: The ground is shaking!
=> END
```

```gdscript
## Shakes the screen. The dialogue waits for it to finish before moving on.
func shake(strength: float = default_shake_strength, duration: float = default_shake_duration) -> void:
    await shake_screen(strength, duration)
```

Because `shake` awaits the effect, the next line of dialogue waits for it to finish. Writers don't need to think about timing.

Missing assets give a warning and the scene keeps playing, so one bad path can't crash a chapter.

---

## Speaker Focus

When a character speaks, they're lit up and the other characters dim and shrink slightly, so conversations with several characters stay readable:

```gdscript
func _focus_character(character_sprite: Sprite2D, talking: bool) -> void:
    # One tween per sprite, so a fast exchange doesn't leave two fighting.
    var running: Tween = _focus_tweens.get(character_sprite, null)
    if running != null and running.is_valid():
        running.kill()
    var tween: Tween = create_tween().set_parallel()
    tween.tween_property(character_sprite, "modulate",
            Color(1, 1, 1) if talking else Color(0.55, 0.55, 0.62), 0.15)
    tween.tween_property(character_sprite, "scale",
            Vector2.ONE if talking else Vector2(0.95, 0.95), 0.15)
    _focus_tweens[character_sprite] = tween
```

Each sprite keeps track of its running tween. When players click through lines quickly, the old tween is killed before a new one starts.

The dialogue box also has reader controls: text speed and font size, which are remembered between sessions, plus auto-advance and a skip button.

---

## In-Editor Preview

`ChapterPlayer` is a `@tool` script, so a chapter can be staged inside the Godot editor without running the game:

1. Assign a chapter to `current_test_chapter`
2. Tick `editor_setup_chapter` to spawn its background and characters in the viewport
3. Drag, flip or re-texture the characters by hand
4. Tick `update_metadata` to write the positions, flips and textures back into each `CharacterData` resource

```gdscript
@export var update_metadata := false:
    set(value):
        if value:
            _update_characters_metadata()
            update_metadata = false
```

The inspector checkboxes work as buttons: they run an action and reset themselves. Writers lay scenes out visually instead of typing coordinates.

---

## Challenges

The biggest risk with a content-heavy system is that player saves break as the content changes. Writers will rename files, reorder chapters and add new stories long after players have started.

Keying everything to stable ids, keeping the saved state in a dependency-free class and testing it against old save formats means writers can reorganize content freely without breaking anyone's progress.
