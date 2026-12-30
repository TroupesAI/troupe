# Troupe authoring guide

This guide shows how to build common stories from Troupe's primitives. It is informative; [Troupe Format](../spec/format.md) is the normative document, and "Format 7.2" means its section 7.2.

## Patterns

Most patterns are built from entries, variables and conditions.

### Author's notes and player boundaries

Players' lines and veils go in the session's `boundaries`, which hold for the whole session. An author's note is a session entry on the root, placed in `system`:

```json
{ "id": "note", "position": "system", "text": "Keep the pace slow; let silences land." }
```

Replacing it later is another session entry with the same ID, and `"disabled": true` removes it. A reminder every few rounds is `"when": "round % 4 == 0"` with a `depth`.

### Goals and arcs

A scenario `enum` `phase` tracks where play stands, and a model moves it on when its description says a phase is done:

```json
{ "id": "phase", "type": "enum", "values": ["setup", "heist", "escape"], "oneWay": true,
  "description": "The heist's phase: setup until the crew enters the manor, heist until they hold the lantern, then escape." }
```

Entries gated on it give each phase its goals and direction:

```text
{ "id": "goal_setup", "knownBy": ["elena"], "when": "state.phase == 'setup'", "text": "Elena wants to prove the plan works without Kai." },
{ "id": "goal_escape", "knownBy": ["elena"], "when": "state.phase == 'escape'", "text": "Elena will protect Kai at any cost." }
```

`oneWay` tells the model to move only forward through `values`. A smaller beat written in plain words is a model-set one-way `bool`, as Format Appendix B.2 does with `kai_confessed`.

### Relationships

A character's feelings toward everyone in the cast are its own keyed variable:

```json
{ "id": "feelings", "type": "int", "per": "cast", "min": -100, "max": 100, "maxStep": 15,
  "description": "How {{char}} feels about each person." }
```

An entry on the character shows its feelings toward the player's character: `{"id": "toward", "knownBy": ["kai"], "text": "{{char}} toward {{player}}: {{own.feelings.player}}."}`. Its conditions read a key with brackets: `"when": "own.feelings[player] < -50"`.

### Inventory

A `set` without `values` holds free-form items: `["rope", "a silver chalice"]`. For quantities, use an `int` with `per: "*"` and `min: 0`, changed as `{"state.inventory.torch": 2}`. Setting a key back to 0 removes it, and keys render with underscores as spaces.

### Rosters and newcomers

Make the people who matter characters, with a `summary` for when they are offstage, and the rest world entries with their names as keywords. Someone new who appears during play joins the session's characters.

Mark a surprise character `spoiler` in the cast to start them offstage. Keep their identity out of the briefing and other characters' summaries. Check the macros too. A briefing that shows `{{state.trust}}` can give away every name in the cast (Format 9).

### Companions that remember

The [beginner's guide](beginners.md#9-companions-who-remember) builds one: a `closeness` variable of the character's own, and memories as session entries with `retrievable` (Format 11.3).

### Time awareness

`elapsed`, `hour` and `weekday` let a companion notice time. `hour` and `weekday` read the local time at the offset of the latest message's `at`, the evaluation point (Format 10.1), and are −1 when it has none: `{"id": "late_night", "when": "hour >= 0 && hour < 5", "text": "It is the middle of the night where {{player}} is."}`. `"when": "elapsed >= 86400"` notices that the player has been away for a day.

### Point-in-time canon

A one-way `enum` `chapter`, with entries gated on it, keeps a canon character from knowing events after their moment in the canon.

### Casts from several stories

Copy the characters into a new story, add a scenario with a cast, and rename clashing IDs. Carry over their credits in `about`, for example "Elena from The Lantern Heist by Sakura (CC BY 4.0)." Before adding characters or worlds to an existing story, spell out any default casts or world lists you want to keep. In a story, a renamed ID appears in:

- cast members, `knownBy`, speakers, example speakers, `scenario.worlds` and location `parent`;
- `per` lists and the keys of `initial` objects;
- opening `set` state keys and values: `state.kai.nerve`, `state.trust.kai`, `scene.present`, `scene.location`;
- enum and set `values`, their `labels`, and string state values that hold character or location IDs;
- `state` and `own` macro paths at any segment, such as `{{state.trust.kai}}` and `{{own.feelings.kai}}`;
- CEL member paths such as `state.kai.nerve`, and string literals in CEL that name it, such as `'kai' in scene.present`.

Each character brings its own entries and variables. Check references to other characters, worlds and scenario variables before reusing it.
