# Troupe authoring guide

This guide shows how to build common stories from Troupe's primitives. It is informative; [Troupe Format](../spec/format.md) is the normative document, and "Format 7.2" means its section 7.2.

## Patterns

Most patterns are built from entries, variables and conditions.

### Session notes and branch changes

Put preferences and limits for every branch in the session header's `note`, such as `"Keep the pace slow. Leave injuries offscreen."` The note gives direction outside the story. Its text stays literal and anyone with the file can read it.

For a change on one branch, add an entry to the message where it begins. A session entry always names its audience. Its text is literal, even if it quotes a macro.

```json
{ "id": "route", "knownBy": ["kai", "elena"], "text": "Kai and Elena agreed to meet at the east stair." }
```

A later message can replace the plan by adding an entry with the same ID, or end it with `"drop": ["session/route"]`. A replacement goes last. A message can also end a story entry, for example `"drop": ["worlds/veyra/guards"]` if the guards have deserted. Drops take effect before additions on that message (Format 11.3).

### Portraits and attachments

Use `avatar` for a character's main portrait. Describe alternate portraits in `images` with tags such as `["nervous", "guard uniform"]`. An app can choose a portrait from these hints.

Add an image, sound or video to an opening or message as a part. This example uses a recording from the same package.

```json
{ "type": "audio", "src": "sounds/bell.mp3", "alt": "The harbor bell tolls seven times." }
```

Give each clip a description for readers who can't play it. To trigger lore with the word "bell", put it in a text part. Keywords skip `alt` (Format 7.2, 12.2).

### Sharing a story or a session

For a story with separate media files, put `story.json` and its media in a `.troupe` ZIP. To share a session, put `session.jsonl` and its media in a `.troupe-session` ZIP. Include the story and its media too if you want the recipient to have the same defaults (Format 11.6, 12.1).

When you change only a story's title, the editor keeps its media and extra package files byte for byte, even clips it can't play (Format 15.1).

Keep a copy of a newer file before renaming IDs in an older editor. It preserves unfamiliar fields but can't update references inside them (Format 13, 15.1).

An app may convert a story or session when you import it into your collection. It might strip location data from images or leave out features it doesn't support. A later export gives you the converted copy, so keep the original.

Make a fresh package for publication. Check image metadata, extra files and `ext` for private data.

### Goals and arcs

A scenario `enum` `phase` tracks where play stands, and a model moves it on when its description says a phase is done:

```json
{ "id": "phase", "type": "enum", "values": ["setup", "heist", "escape"], "oneWay": true,
  "description": "The heist's phase: setup until the crew enters the manor, heist until they hold the lantern, then escape." }
```

Give each phase its own goals with entries in the scenario.

```text
{ "id": "goal_setup", "knownBy": ["elena"], "when": "state.phase == 'setup'", "text": "Elena wants to prove the plan works without Kai." },
{ "id": "goal_escape", "knownBy": ["elena"], "when": "state.phase == 'escape'", "text": "Elena will protect Kai at any cost." }
```

`oneWay` tells the model to move only forward through `values`. For an event like Kai's confession, use a one-way `bool`. Keep it in Kai's `variables` so its description doesn't reveal his secret (Format Appendix B.2).

### Chance and lasting consequences

For a passing detail, use `{{random::rain::fog::clear skies}}` in a story entry. Repeating an option increases its odds. To skip the detail some rounds, give the entry a `chance` below 100.

If rain closes the road, record the closure in state or a message. A new round brings a fresh choice, and an app reopening the session may draw differently (Format 7.2, 9).

### Relationships

A character's feelings toward everyone in the cast are its own keyed variable:

```json
{ "id": "feelings", "type": "int", "per": "cast", "min": -100, "max": 100, "maxStep": 15,
  "description": "How {{char}} feels about each person." }
```

An entry on the character shows their feelings toward the player's character with `{{own.feelings[player]}}`. Its condition can read the same key, as in `"when": "own.feelings[player] < -50"`. Use `initialFor` to give one cast member a different start, as in `"initialFor": {"boss": 50}` for the seat `boss`.

### Who holds an object

Use a `character` variable to track who carries the lantern.

```json
{ "id": "holder", "type": "character", "labels": { "": "no one" },
  "description": "Who carries the lantern." }
```

In a scenario entry, `{{state.holder}}` shows "no one" at first and "Kai" after `"state.holder": "kai"`. A `set` of character IDs shows the IDs as written. For a crew, a `bool` with `per: "cast"` pairs each character's name with their membership.

### Inventory

A `set` without `values` holds free-form items like `["rope", "a silver chalice"]`. For quantities, use an `int` with `per: "*"` and `min: 0`. Record the whole inventory each time it changes.

```json
{ "state.inventory": { "torch": 0, "silver chalice": 1 } }
```

`{{state.inventory['silver chalice']}}` shows 1. Leave the torch out of the next inventory to remove it. Its count still reads 0, but `'torch' in state.inventory` becomes false.

A long inventory can exceed the 20,000-character substitution budget. Use a specific key in an opening where possible. If an opening exceeds the budget or the complete message would exceed 32 MiB, it cannot be saved (Format 9, 14).

### Rosters and newcomers

Give players seats like `{"seat": "boss"}` for characters they bring. To reserve a story character for a player, use `{"character": "kai", "player": true}`. Kai joins the cast when `scene.players` first lists him. If the root's final list leaves him out, the opening skips his lines (Format 11.1). A player can also take over an ordinary cast member.

Someone new can join during play. Put their character in the header, using the seat ID if they fill one. On the message where they join, update `scene.players` for who plays and `scene.present` for who is there. Until a seat is filled on that branch, a `character` variable naming the seat shows its ID unless it has a label.

Mark a surprise character `spoiler` to start them offstage. Even `knownBy: "everyone"` waits for their first appearance to share their entries with others. To give someone prior knowledge, list them by ID in `knownBy`. Once revealed, public entries can still activate after the character leaves. To require their presence, add `"when": "char in scene.present"` to the character's entry.

Keep their identity out of previews. Check the macros too. A briefing that shows `{{state.trust}}` can give away every name in the cast (Format 9).

### Companions that remember

The [beginner's guide](beginners.md#9-companions-who-remember) builds one: a `closeness` variable of the character's own, and memories as session entries with `retrievable` (Format 11.3).

### Time awareness

`hour` and `weekday` read the local time of the latest player message with content, so `"when": "hour < 5"` means the player wrote before 5 a.m. Use `"when": "elapsed >= 86400"` for a gap of at least a day between the last message with content and the start of the players' next turn. Without the required timestamps these tests are false (Format 10.1).

### Point-in-time canon

A one-way `enum` `chapter`, with entries gated on it, keeps a canon character from knowing events after their moment in the canon.

### Casts from several stories

Copy the characters with their entries and variables into a new story. Give the new story its own ID and carry over credits in `about`, for example "Elena from The Lantern Heist by Sakura (CC BY 4.0)." Before adding characters or worlds to an existing story, spell out any default casts or world lists you want to keep.

A character or world reads its own variables through `own`. Put rules that use more than one owner's variables in the scenario, where `characters.kai.nerve`, `worlds.veyra.tide` and `state.bell` can appear together. Before reusing a character, check references to people and places. Rename clashing IDs everywhere they appear.

- The cast, `knownBy`, speakers (including examples), `scenario.worlds` and location `parent`.
- `initialFor` keys and the starting values and labels of `character` variables.
- Opening `set` keys and values, including `state.trust.kai`, `scene.present` and `scene.location`.
- Macro and condition paths, quoted keys and ID comparisons like `'kai' in scene.present`.
