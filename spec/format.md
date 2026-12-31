# Troupe Format

**Version 0.16 (draft)** · December 31, 2026

Troupe is an open file format for AI roleplay: characters, the worlds they live in, the scenarios that bring them together, and sessions: scenarios as people play them, with their state and every change recorded. A story can hold a single character or a full cast.

This document defines the files and what every field means.

> **Status.** Breaking changes are allowed until 1.0. A conformance suite accompanies this draft.

## Contents

1. [Overview](#1-overview)
2. [Conventions](#2-conventions)

**Part I: Authoring**

3. [Story](#3-story)
4. [Character](#4-character)
5. [World](#5-world)
6. [Scenario](#6-scenario)
7. [Entries](#7-entries)
8. [Variables](#8-variables)
9. [Macros](#9-macros)
10. [Conditions](#10-conditions)

**Part II: Sessions**

11. [Session format](#11-session-format)

**Part III: Interchange**

12. [Files and packaging](#12-files-and-packaging)
13. [Extensions and versioning](#13-extensions-and-versioning)
14. [Security and limits](#14-security-and-limits)
15. [Conformance](#15-conformance)

**Appendices:** [A Schemas](#appendix-a-json-schemas) · [B Examples](#appendix-b-examples) · [C Design decisions](#appendix-c-design-decisions) · [D References](#appendix-d-references)

---

## 1. Overview

### 1.1 Goals

- **Recorded.** A session records what happened on each branch. Editing a story can change defaults but leaves the record intact.
- **Small.** A few primitives that compose.
- **Multi-character.** Casts, several players, a narrator and per-character knowledge are built in, and characters stay self-contained when combined.
- **State without code.** Stats, relationships and inventories are typed variables that players and models change. Files hold no rules that run.
- **Model-agnostic and safe to share.** Files hold data and sandboxed conditions, never scripts or model-specific syntax.

Non-goals: how apps play files (prompt assembly, entry selection, deciding when state changes, fitting a long session into a model's context, model calls and their output), rules engines, prompt templates and sampler settings, image and voice generation, app UI, accounts, sync and scripting.

### 1.2 Documents

This document and its JSON Schemas (Appendix A) are the normative parts of Troupe. The schemas are normative for structure, the prose for meaning. Appendices B and C and the [guides](../README.md#guides) are informative; Appendix D lists references. "Format 7.2" means section 7.2 of this document, as the guides and the conformance suite cite it.

### 1.3 Object model

```text
Story  (.troupe.json)
├── characters[]   identity, entries, own variables
├── worlds[]       locations, entries, own variables
└── scenarios[]    cast, openings, entries, variables

Session  (.troupe-session.jsonl)  a header and a forest of messages
```

Four ideas carry the format:

1. **Entries** are all conditional text for the model: lore, instructions, secrets, goals, notes and memories (section 7).
2. **Variables** hold typed state. Players or a model change them (section 8).
3. **Conditions** gate entries (section 10).
4. **Sessions** are forests of messages that record every change (section 11).

### 1.4 A first example

This is a complete story: a character, and a scenario to play with them. Each opening is an alternative first message.

```json
{
  "troupe": "0.16",
  "kind": "story",
  "characters": [
    { "id": "elena", "name": "Elena Voss", "description": "A meticulous thief and mapmaker. Calm, exacting, dry humor." }
  ],
  "scenarios": [
    {
      "id": "workshop",
      "openings": [
        { "id": "late", "content": [{ "speaker": "elena", "text": "You're late. Sit down, and don't touch the maps." }] }
      ]
    }
  ]
}
```

Appendix B builds up to a story with lore, several characters and state.

---

## 2. Conventions

### 2.1 Requirement keywords

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as described in RFC 2119 and RFC 8174, and only when written in capitals.

### 2.2 Values

- Documents are I-JSON (RFC 7493): UTF-8 without a byte order mark, no duplicate member names, no surrogate or noncharacter code points, written or escaped, and numbers within the range of an IEEE 754 double. Unlike RFC 7493, a number may have more precision than a double holds, and is rounded to the nearest double. Integer fields are within ±(2^53 − 1), which the schemas require, so a value outside it is `SCHEMA` (section 15.3). Writers write integers without a fraction or exponent, but a number with a zero fraction, such as `8.0`, is still an integer.
- **Empty values.** `null` never appears in a field this spec defines or in a state value. Omit empty optional fields. The exceptions are `ext`, state values (`""`, `[]` and `{}`), and `[]` in `scenario.worlds`, a story's `warnings` and a variable's `by`. Names, variable descriptions and the strings in lists such as `tags`, `keywords` and `values` are never empty, and an example exchange has at least one line.
- **Defaults are normative.** Every default stated in this document or its TypeScript comments applies when a field is absent. Optional boolean flags default to `false`.

### 2.3 Identifiers

| Kind | Grammar |
| --- | --- |
| Author IDs: characters, seats, worlds, scenarios, locations, entries, openings, variables | `^[a-z][a-z0-9_]{0,63}$` |
| Message, session and story IDs | `^[A-Za-z0-9_-]{1,64}$` |

- Author IDs MUST NOT be reserved words: `as`, `break`, `const`, `continue`, `else`, `false`, `for`, `function`, `if`, `import`, `in`, `let`, `loop`, `namespace`, `null`, `package`, `return`, `true`, `var`, `void`, `while`.
- Characters, seats, worlds and scenarios MUST NOT use the IDs `char`, `player`, `narrator`, `everyone` or `session`. The ID `you` is reserved among them for seats and session characters.

| IDs | Unique among |
| --- | --- |
| Characters, seats, worlds and scenarios | All four together in a story. Different scenarios may use the same seat ID |
| Session characters and worlds | Both together in the header |
| Entries, variables | Each within its owner. Entries added by messages have distinct IDs within each message |
| Locations | Within the story and separately within the header |
| Cast members and `worlds` | A scenario names each character, seat and world at most once |
| Openings | The same scenario |
| Messages | The session |

### 2.4 References

- Objects refer to each other by plain ID. Each ID in a reference must be valid for its kind (section 2.3), even when the definition may be absent (section 11.6).
- An **entry reference** names the owner's kind, ID and entry, as in `characters/kai/deal`, `worlds/veyra/guards` or `scenarios/heist/clock`. Entries added by messages use `session/<id>`.
- State uses dots (section 8.2), as in `state.trust.kai` and `characters.kai.nerve`.

### 2.5 Text

Model-facing text is Markdown (CommonMark 0.31.2). Names, authors, aliases, taglines, entry titles, keywords and display labels are single lines. Line breaks are CR, LF, U+2028 and U+2029.

Timestamps are RFC 3339, with an uppercase `T`, an uppercase `Z` or a numeric offset such as `+02:00`, and no leap seconds. Language tags are BCP 47.

---

# Part I: Authoring

## 3. Story

A story is the document authors publish: the spec version and publishing metadata, stated once, and its characters, worlds and scenarios in any mix.

```ts
interface Story {
  $schema?: string;
  troupe: string;                  // spec version, e.g. "0.16"
  kind: "story";
  id?: string;                     // a random ID, such as a UUID; lets sessions find the story
  name?: string;                   // the title
  tagline?: string;                // one line about the story
  version?: string;                // for people: "1.2", "winter edit"
  authors?: string[];              // who made it
  about?: string;                  // overview, credits and license in Markdown for people only
  language?: string;               // BCP 47
  tags?: string[];
  rating?: "general" | "mature" | "explicit";
  warnings?: string[];             // content warnings, free text; [] for none
  cover?: string;                  // image (section 12.2)
  characters?: Character[];
  worlds?: World[];
  scenarios?: Scenario[];
  ext?: Ext;
}
```

- **`id`** stays the same across revisions. A derivative such as a remix or translation takes a new ID.
- **`rating`** covers the strongest material in the story, including its media and the scenes the author intends it to lead to. `general` has no material intended only for adults. `mature` covers adult themes such as drug use, sex or graphic violence, without explicit sexual detail. `explicit` includes explicit sexual content.
- An absent `rating` or `warnings` says nothing about the content.
- **Previews.** Story and scenario names and taglines, `about`, briefings and character names and summaries are intended for players before play. A `spoiler` cast member's name and summary are exceptions until revealed (section 6.1). Previews include whatever their macros reveal (section 9). Other text may give away the plot. Warnings apply even when they reveal a spoiler.

---

## 4. Character

A character is anyone who can take part in a scenario, played by a model or by a **player**, a person playing. A character carries its own entries and variables.

```ts
interface Character {
  id: string;
  name: string;                    // what people and models call them
  aliases?: string[];              // other names, including a full name
  description: string;             // Markdown
  summary?: string;                // short version of the public description
  examples?: Line[][];             // sample exchanges
  entries?: Entry[];               // lore, direction, secrets, goals (section 7)
  variables?: Variable[];          // the character's own state, read as own.<id> (section 8)
  avatar?: string;                 // main portrait
  images?: { src: string; tags: string[] }[];
  ext?: Ext;
}

interface Line {
  speaker?: string;                // "char", "player" or a character ID; absent for narration
  text: string;
  ext?: Ext;
}
```

- **`description`** tells who the character is, as others may know them. A `summary` is a shorter account for the same audience. Secrets belong in entries (section 7.4).
- **`examples`** show how the character talks. A `char` or `player` speaker means what `{{char}}` or `{{player}}` would in this character's text (section 9). Examples are never part of history.
- **`images`** lists alternate portraits (section 12.2). Tags describe each one, as in `["angry", "guard uniform"]`. Portrait selection is up to the app.

---

## 5. World

A world is a setting that scenarios share, with its own entries and variables.

```ts
interface World {
  id: string;
  name: string;
  description?: string;            // always-on overview
  locations?: Location[];
  entries?: Entry[];
  variables?: Variable[];          // e.g. time of day, read as own.<id> by the world's entries
  ext?: Ext;
}

interface Location {
  id: string;
  name: string;
  description?: string;
  parent?: string;                 // the containing location; no cycles
  image?: string;
  ext?: Ext;
}
```

---

## 6. Scenario

A scenario is what people play: who takes part, how it starts, its state and its direction.

```ts
interface Scenario {
  id: string;
  name?: string;
  tagline?: string;
  premise?: string;                // the situation
  briefing?: string;               // for the players, not models
  mode?: "characters" | "narrator";   // "characters"
  narratorName?: string;           // what text calls the narrator, in the story's language; "the narrator"
  cast?: CastMember[];             // section 6.1
  worlds?: string[];               // world IDs; every story world; [] for none
  openings?: Opening[];            // alternatives for the first message
  entries?: Entry[];
  variables?: Variable[];          // shared state, read as state.<id>
  ext?: Ext;
}

interface CastMember {
  character?: string;              // a story character, or give a seat instead
  seat?: string;                   // the ID a player brings a character under
  player?: boolean;                // character only, reserved for a player
  spoiler?: boolean;               // character only, starts offstage
  notes?: string;                  // who they are in this scenario
  ext?: Ext;
}

interface Opening {
  id: string;
  name?: string;                   // for people, not models
  set?: Record<string, Value>;     // starting values (section 8.5)
  content?: Part[];                // the opening message, if any
  ext?: Ext;
}
```

### 6.1 Cast

- A cast member names either a `character` or a **seat**, a place for a character a player brings. The default cast is the seat `you` followed by every story character in story order. A cast can be all seats.
- A story can refer to a seat by ID before it is filled, as in `"state.trust.boss": 60` or `"knownBy": ["boss"]`. A character marked `player` reserves an existing role for a player. Vacant seats and unclaimed roles stay out of the cast (section 11.2).
- A **`spoiler`** character starts offstage, even when a player claims the role. The first message on a path, root included, whose `scene.present` lists the character reveals them on that path. Leaving the scene does not undo the reveal.

### 6.2 Modes

- **`characters`**: each model-played character speaks in its own messages, written for that character alone. The **narrator** may also write messages describing the scene.
- **`narrator`**: the narrator writes the whole scene, including every character's lines.

Every model message is **written for** one character or the narrator; its `char` names the character (section 11).

### 6.3 Openings

- Each opening played makes a root message (section 11.1). Conditions see its ID as `opening`.
- `set` gives starting values, such as `{"scene.location": "vault", "state.bell": 11, "characters.kai.nerve": 2}`.
- Without `content`, the opening sets up the scene for the first reply.

### 6.4 What a session uses

The worlds **in use** are the scenario's `worlds` and any the session adds. All locations remain available, including those in unused worlds. The characters in use are the cast at the evaluation point (sections 10.1 and 11.2). The variables in use belong to the scenario and those worlds and characters.

---

## 7. Entries

An entry is a piece of text for the model, active when its conditions hold: lore, a standing instruction, a style reminder, a secret, a goal, a note, a memory. Every entry has the same shape wherever it lives, and an owner's entries are in the order they are meant to be read.

```ts
interface Entry {
  id: string;
  text: string;
  title?: string;                  // a short name

  keywords?: string[];             // words that activate it
  retrievable?: boolean;           // retrieved on demand
  when?: string;                   // condition that must hold
  chance?: number;                 // percent from 0 to 100, fractions allowed; 100
  priority?: number;               // integer 0–100; 50
  position?: "system" | "context";   // "context"
  depth?: number;                  // integer ≥ 0; inside the history instead (section 7.3)
  knownBy?: string[] | "everyone"; // audience (section 7.4)
  disabled?: boolean;
  ext?: Ext;
}
```

### 7.1 Where entries live

| Owner | Applies |
| --- | --- |
| A world | while the world is in use |
| A character | while the character is in the cast, even offstage |
| A scenario | always |
| A message (`session`) | from that message onward on its path (section 11.3) |

### 7.2 Activation

- An entry with neither `keywords` nor `retrievable` needs no trigger. Otherwise it needs a keyword match or, for a `retrievable` entry, retrieval by the app.
- **Scanned text.** Take the current round and the preceding round on the path through the evaluation point (sections 10.1 and 11.1). Keep the last 20 messages with content that aren't hidden. Within those messages scan each text part known to the recipient (section 11.5) separately and in full. For speech use the speaker's name at that message (section 11.2), `: ` and the text. For narration use just the text.
- **Matching.** A keyword matches a contiguous span of the scanned text after folding both. First strip one leading `*` and one trailing `*` if present. Each waives all boundary checks at its end. Thus `dragon*` matches "dragons" and `*wyrm*` matches "lindwyrms". Other stars and all slashes are literal. An empty result, including from `*` or `**`, never matches. Folding and word boundaries use the app's own Unicode version.
- **Folding** applies only to keyword search, in this order:
  1. Remove characters with the `Variation_Selector` property. Apply NFKC without inserting U+034F.
  2. Remove U+0640 and marks in U+0591–U+05C7 or U+0610–U+06ED.
  3. Replace `‘`, `’`, `ʼ` and `׳` with `'`, and `‐` (U+2010) with `-`. Apply simple case folding (mappings C and S).
- **Word boundaries.** Check the two ends independently. A match cannot end before a mark. Otherwise either end may fall anywhere except between two letters, marks or numbers (Unicode categories L, M and N). Even there, allow a boundary if either character is `ー` (U+30FC) or has the `Script` property Han, Hiragana, Katakana, Bopomofo, Yi, Hangul, Thai, Lao, Khmer, Myanmar, Tibetan, Tai Le, New Tai Lue, Tai Tham, Tai Viet, Javanese, Balinese, Batak or Cham. A match still cannot start between two Hangul characters.
- **`when`** narrows any kind. `hit()` uses the same scan and matching rules, so `"when": "hit('glass') && !hit('guard')"` requires "glass" without "guard".
- An entry activates only when it applies (sections 7.1 and 11.3), the character or narrator being written for knows it (section 7.4), and its condition, if any, holds. A `disabled` entry never activates.
- **`chance`** is the probability in percent of activating an otherwise eligible entry. A value of 0 rules it out and 100 lets it through. Check all other requirements again for each reply.
- **Draws.** During play each round (section 11.1) has one independent result for each entry's `chance` and each occurrence of `random` in entry text (section 9). Replies and retries in the same round share those results. A round belongs to its first player message with content, or to its root for round 0. Editing or replacing that message gives fresh draws from there on. Editing or replacing an entry gives that entry fresh draws, even under the same ID. Unrecorded draws need not repeat when a session is reopened.
- **`priority`** gives the author's order of preference when only some active entries fit. Higher numbers take precedence.

### 7.3 Placement

- `"system"`: standing direction, such as tone, rules or an author's note.
- `"context"` (default): what the model needs to know.
- **`depth`** *d* places an entry inside the history, the messages on the path with content that aren't hidden, with *d* of them after it: 0 is after the last, and a depth greater than the history places it before the first. An entry with `depth` has no `position`.

### 7.4 Knowledge

- In either mode the narrator knows every character and entry, all state and all message parts except those of hidden messages (section 11.4).
- By default, only the owner and narrator know a character's **entries**. Everyone knows scenario and world entries by default. Entries added by messages require `knownBy`.
- **`knownBy`** is `"everyone"` or a list of IDs. Everyone includes all characters defined in the story and session, even outside the cast. A list replaces the character audience even for the owner. It never excludes the narrator. `["narrator"]` makes an entry narrator-only. Until a `spoiler` owner is revealed, other characters know its entries only if listed by ID.
- A character's **profile** comprises its name, aliases, description, summary and cast notes. Until the character joins the cast, only the narrator knows it. In the cast, everyone knows it except that an unrevealed spoiler's profile stays between that character and the narrator. Examples and character variables stay between their owner and the narrator even after a reveal.
- Everyone knows the premise, world and location descriptions, and scenario and world variables. Public cast lists omit unrevealed spoilers. An explicit substitution (section 9) shares its result with the audience of the surrounding text, even when it names a spoiler or gives a private value.

Section 11.5 defines who knows a message part. Knowledge describes the fiction.

---

## 8. Variables

State is what a session tracks: a bell count, trust, an inventory, a phase. A variable declares its type, its valid values and who is meant to change it.

```ts
type KeyValue = boolean | number | string | string[];  // integers, distinct nonempty strings in lists
type Value = KeyValue | Record<string, KeyValue>;

interface Variable {
  id: string;
  name?: string;                   // display name
  type: "bool" | "int" | "string" | "character" | "enum" | "set";
  values?: string[];               // distinct, for enum and set
  labels?: Record<string, string>; // display names for bool, character, enum and set values
  min?: number;                    // integers; int only
  max?: number;
  initial?: Value;                 // default by type
  per?: "cast" | "*";              // one value per key (section 8.3)
  initialFor?: Record<string, KeyValue>;  // overrides for individual cast members
  description: string;             // what it means and what moves it
  by?: ("player" | "model")[];     // distinct; default ["model"]
  maxStep?: number;                // integer ≥ 1; int only
  oneWay?: boolean;                // only moves forward
  spoiler?: boolean;               // the value and its changes are spoilers for players
  ext?: Ext;
}
```

### 8.1 Declaring

- **Types.** `bool`, `int` and `string` hold a boolean, an integer and text respectively. `character` holds a character or seat ID, or `""` for no one. `enum` holds one of `values`, which it requires. `set` holds distinct nonempty strings, drawn from `values` when given. Labels on a `bool` use the keys `"true"` and `"false"`.
- **Bounds.** For an `int`, `min` MUST NOT exceed `max`.
- **Defaults.** Without `initial`, a `bool` starts as `false`, an `int` as `0` raised to `min` or lowered to `max`, a `string` or `character` as `""`, an `enum` as the first of `values`, and a `set` as `[]`.
- **`by`** says who is meant to change the variable: `player`, the people playing, and `model`, a model's output. With `[]` only an opening is meant to set it.
- **`maxStep`** limits how far the model is meant to move an integer in either direction in one message. Without it there is no step limit. **`oneWay`** means numbers only rise, a bool only turns true, a set only gains members and an enum only moves later in `values`. Both apply per key for `per: "cast"`. Neither applies to whole maps.
- `by`, `maxStep` and `oneWay` guide whoever records a change. No check compares an opening or a recorded value with them.

### 8.2 Ownership

Scenarios and session messages refer to a variable by its full name, which depends on who declares it.

| Declared by | Full name |
| --- | --- |
| a scenario | `state.bell` |
| a character | `characters.kai.nerve` |
| a world | `worlds.veyra.tide` |

Characters and worlds read only their own variables, as in `own.nerve`. This applies to their text and conditions. Cast notes and openings belong to the scenario. All owners can read the scene.

### 8.3 Keyed variables

- **`per: "cast"`** gives every character in the cast its own value. `initialFor` overrides `initial` by character or seat ID. Write one value at a time, as in `"state.trust.kai": 45`.
- **`per: "*"`** holds a map, empty by default. Keys are nonempty single-line strings. `initial` and each write give the whole map, as in `"state.bag": {"silver chalice": 1, "rope": 0}`. Omitting a key removes it. A missing key reads as the type's default (section 8.1). An explicit zero is still a member.
- Read a key by author ID after a dot, or in brackets with a quoted string, `char` or `player`, as in `state.trust.kai`, `state.trust[player]` and `state.bag['silver chalice']`. Use quoted keys for the literal names `char` and `player`. The dot forms `.char` and `.player` are invalid as keys.

### 8.4 The scene

The scene is built-in state:

| Name | Value |
| --- | --- |
| `scene.location` | A location ID, or `""` |
| `scene.present` | The characters who are there. The others are offstage |
| `scene.players` | The characters people play, in order |

### 8.5 State keys and values

An opening or message writes absolute values in `set`. A **state key** is a scene name or a variable's full name (section 8.2), followed for `per: "cast"` by a dot and a character or seat ID. Scene lists hold distinct IDs in the order written.

- An opening may set `scene.location`, `scene.present` and variables of its scenario or of any story character or world. It can name a character or seat even before it joins the cast.
- Authored values in `initial`, `initialFor` and openings must match the declaration, including the type of every map value, `values`, `min` and `max`. All state values, recorded ones included, obey the value limits of section 14.

### 8.6 State at a message

- **Starting state.** Start with the variables in use at their declared starting values, `scene.location` as `""`, `scene.players` as the characters people play in order and `scene.present` as the cast in order except for `spoiler` members. With no players the seats and reserved roles are vacant.
- **At a message**, take the path through that message. The scene starts with the root's recorded lists and location. Each state key in use has the last compatible value written to it on the path, otherwise its starting value in the story and session being read. A `"cast"` key comes into use with its character. A write made before the key came into use still counts.
- **Compatibility** requires the right shape and JSON type. Booleans, integers, strings (including `character` and `enum`) and lists of strings are distinct. A whole map must be an object with every member of the right type. Ignore an incompatible write as a whole. Keep compatible values as written, including set order, even outside today's bounds or choices. Never reapply an opening on replay.

---

## 9. Macros

Macros are the only substitution in text.

| Macro | Resolves to |
| --- | --- |
| `{{char}}` | The name of the character the text belongs to (below) |
| `{{player}}` | The name of the player's character being answered (below) |
| `{{<name>}}` | A state value, as in `{{state.bell}}`, `{{own.nerve}}`, `{{characters.kai.nerve}}`, `{{state.trust[char]}}` or `{{scene.present}}` |
| `{{random::<a>::<b>…}}` | One option, each equally likely |
| `{{// <comment>}}` | Nothing; a note for authors |

- **`{{char}}`** is:
  - in an opening's part, the character speaking it, if any,
  - in a character's text, that character,
  - in cast notes, the character or the seat's occupant,
  - elsewhere, the character being written for, or the scenario's `narratorName` when writing for the narrator.
- **`{{player}}`** is the `char` of the latest player message with content on the path whose `char` is in the current `scene.players`, otherwise its first member. Part speakers have no bearing on it. When either macro names no one, leave it as written.
- **State names** are scene names (section 8.4) and the variables available to the text's owner (section 8.2). A keyed variable may include a key (section 8.3). In brackets, `char` and `player` mean the corresponding character IDs. Without a character the lookup renders as nothing. A quoted key uses the string syntax of section 10.2. Inside it `}}` and `::` are ordinary text.
- **Rendering.** A label takes precedence. If the variable lists `values`, ignore labels outside that list, even on replay. Without a label, a `character` value, a cast key and the IDs in the scene render as names (section 11.2). Other strings and inventory keys render literally. Integers render in decimal and booleans as `true` or `false`. Join list items or map pairs with `, `, rendering a pair as `Key: value`. Use cast order for `"cast"` and code point order for `"*"`. Empty collections render as nothing. Never scan a substituted value again.
- **Parsing.** Scan left to right. `\{{` produces a literal `{{`, and `\\` a literal `\`. A comment runs from `{{//` to the next `}}`. No spaces are allowed in macros outside comments, quoted keys and options. At a `{{` that starts no recognized form, keep the first `{` and continue at the next character. Thus `{{future}}` stays literal, but `{{future::{{player}}}}` still resolves `{{player}}`.
- **`random`** is allowed only in entry texts where macros resolve and in opening content. Separate at least two options with `::` and end with `}}`. Options must be nonempty before substitution. Scan each option as ordinary text with macros, except that `random` cannot nest. Only `::` and `}}` outside those macros separate or close options. In `{{random::{{char}} sees rain::fog}}`, replies in one round share the option index (section 7.2) and resolve that option for each recipient. An opening draws once per occurrence when making its root.
- **Checks.** When reached by the scan, `{{state.`, `{{characters.`, `{{worlds.`, `{{own.`, `{{scene.`, `{{random::` and `{{//` must start valid macros (`INVALID_MACRO`). Check all options. A referenced variable must be declared in the same document and in scope for the text (section 8.2).
- **Missing values.** A declared variable outside use, or one lost when a header replaces its owner, renders as nothing. So does a missing cast key or a path below a scalar. For a missing inventory key use section 8.3.
- **Size.** Substitutions in one text may contribute at most 20,000 Unicode code points. Count a selected option once in full, after substitution. Literal text outside macros and escapes cost nothing. In order from the left, omit a substitution that would exceed the remaining budget and continue with the next one. In an opening, fail the write instead, without drawing again.
- **Which state.** Resolve an opening against the final root state (section 11.1). Elsewhere use the evaluation point (section 10.1).
- **Where.** Macros resolve in every `description`, in summaries, dialogue examples, premises, briefings, cast notes and entry texts, and in the `text` and `alt` of opening parts. This includes a session header's characters and worlds. Every other string is literal, including the header's `note` and all message text, even a saved opening or an entry added by a message.
- **Escaping.** When copying a player's or model's words into text where macros resolve, a writer MUST preserve those words literally after resolution.

---

## 10. Conditions

An entry's `when` is a boolean expression.

### 10.1 Environment

The **evaluation point** is the parent of the message being written, or the starting state before a root. When no message is being written use the session's head, or the starting state with no players if there is no head.

| Name | Value |
| --- | --- |
| `state.<id>`, `characters.<id>.<id>`, `worlds.<id>.<id>` | A scenario, character or world variable at the evaluation point. A `character` or `enum` is a string, a `set` a list of strings and a keyed variable a map |
| `own.<id>` | A variable of the character or world that owns the expression (section 8.2) |
| `scene.location`, `scene.present`, `scene.players` | The scene |
| `scene.within` | The location ID then its ancestors, innermost first. Stop before a repeated ID or after an unknown one. With no location use `[]` |
| `round` | Rounds so far (section 11.1) |
| `elapsed` | Whole seconds, rounded down, from the last message with content before the latest turn to the first player message with content in that turn. Absent for a negative interval |
| `hour`, `weekday` | The local hour (0–23) and ISO weekday (1–7) of the latest player message with content, at its recorded offset |
| `opening` | The path's opening ID, or `""` |
| `scenario` | The ID of the scenario being played |
| `char` | In a character's entry, that character's ID. Elsewhere, the ID of the character the message is written for, or `""` for the narrator (section 6.2) |
| `player` | The ID of the player's character `{{player}}` means, or `""` |
| `self` | The owner of the expression: a character, world or scenario ID, or `session` |
| `hit(keyword)` | Whether `keyword` matches the entry's scanned text, as keywords do (section 7.2) |

Time values are absent if any message or timestamp they need is missing. Use all fractional digits before rounding elapsed seconds down.

```text
state.bell >= 10 && scene.location == 'vault'
char in scene.present && own.nerve >= 2
'manor' in scene.within && round > 5
'rope' in state.inventory || hit('rope')
state.trust[char] >= 80 && hour < 6
```

### 10.2 Expressions

```text
expr    = and { "||" and }
and     = test { "&&" test }
test    = value [ ( "==" | "!=" | "<" | "<=" | ">" | ">=" | "in" ) value ]
value   = unary [ "%" integer ]
unary   = "!" unary | "(" expr ")" | literal | list
        | "size" "(" name ")" | "hit" "(" string ")" | name
list    = "[" [ literal { "," literal } ] "]"
literal = [ "-" ] integer | string | "true" | "false"
name    = id { "." id } [ "[" ( "char" | "player" | string ) "]" ]
```

- **Tokens.** Read each token in full. An `id` is an author ID (section 2.3). An `integer` is one or more decimal digits `0`–`9` with a value at most 2^53 − 1. Spaces, tabs and line breaks (section 2.5) may separate tokens.
- **Strings** use single or double quotes on a single line. Escape the enclosing quote and backslash with a backslash. The only other escape allowed is for the other quote.
- **Names** come from section 10.1. Use the owner's scope (section 8.2) and select keys as in section 8.3. Scenarios can name variables of any story character or world, even outside use.
- **Session entries** use scenario scope, including session characters and worlds. Check the session independently, including the IDs of owners and variables (section 2.4). For variables of the scenario or of characters or worlds absent from the header, defer checks that need the story until evaluation (section 11.6).
- **Types.** Parentheses can group any value. A condition and the operands of `!`, `&&` and `||` must be booleans. `==` and `!=` compare two booleans, two integers or two strings. Strings compare by code point without folding. `<`, `<=`, `>` and `>=` compare integers. `%` gives the remainder of an integer divided by a positive integer literal, with the quotient truncated toward zero. Thus `-7 % 3` is `-1`.
- **Collections.** A list literal contains literals of one type. `in` tests a scalar against a list of its type or a string against a map's keys. An empty list literal accepts any scalar type and contains nothing. `size` counts list items or map keys.
- **Checks.** A syntax, nesting (section 14), name or type error is a `CONDITION_ERROR`, even in an operand that cannot affect the result.
- **Evaluation.** Reading an absent value is a runtime error. This includes an unavailable time, a variable outside use, a missing cast key or a computed key with no character. A missing key of a `"*"` map instead reads as the type's default (section 8.3). An error propagates through the expression except that `&&` with a false operand is false and `||` with a true operand is true, in either order. An error left at the end makes the condition false.

---

# Part II: Sessions

## 11. Session format

A **session** is a scenario as people play it, every branch included. It is a JSON Lines file: a header line, then one message per line. Messages form a forest: each opening tried, and each first message written without one, is a root; alternative replies and branches are siblings, and a message's **path** runs from its root down to it. Lines end with `\n` or `\r\n`, the last line may end without one, and no line is empty.

```ts
interface SessionHeader {
  $schema?: string;
  troupe: string;                  // spec version (section 13)
  kind: "session";
  id: string;                      // stable across edits and copies of the session
  name?: string;                   // the session's title, for people, not models
  story?: StoryRef;                // the story it is played from
  scenario: string;                // scenario ID
  note?: string;                   // direction for the entire session
  characters?: Character[];        // the players' own, and any others the session adds (section 11.2)
  worlds?: World[];                // worlds the session adds
  head?: string;                   // the last message on the current path; default the last message line
  ext?: Ext;
}

interface StoryRef {
  id?: string;
  name?: string;
  version?: string;
}

interface Message {
  id: string;                      // unique within the session
  parent?: string;                 // absent on roots
  from: "player" | "model" | "system";   // system: neither, such as an opening, a dice roll or an edit to state
  char?: string;                   // the character speaking by default, including a player's
  opening?: string;                // on the root made from an opening, which is a system message
  content?: Part[];
  at?: string;                     // when written, with the local offset
  set?: Record<string, Value>;     // state key → new value (section 8.5)
  entries?: Entry[];               // entries added from here on (section 11.3)
  drop?: string[];                 // entries that stop applying from here on, as distinct references (sections 2.4, 11.3)
  hidden?: boolean;                // left out of what models know (section 11.4)
  ext?: Ext;
}

type Part =                        // speaker: a character ID, or "narrator"; default the message's char
  | { type?: "text"; text: string; speaker?: string; knownBy?: string[] | "everyone"; ext?: Ext }
  | { type: "image" | "audio" | "video"; src: string; alt?: string; speaker?: string; knownBy?: string[] | "everyone"; ext?: Ext };
```

A `StoryRef` contains at least one field. The header's `note` gives direction such as limits or style on every branch. It is outside character knowledge.

### 11.1 Messages

- Every `parent` names a message on an earlier line. A message has at least one of `content`, `set`, `entries` and `drop`.
- **Roots.** A root records the whole scene (section 8.4) and the values explicitly set at the start, including keys not yet in use. Use the root's final `scene.players` as the starting players (section 8.6), even when the message itself changes that list. Apply the opening's `set`, then player choices for variables whose `by` includes `player`, then the message's other changes. Record only the final value of each written key. Untouched variable defaults need no record.
- **Openings.** An opening makes a system root with its `opening` ID and no `char`. If the opening sets `scene.present`, omit seats and reserved roles not filled by the starting players, then append missing players in player order except for `spoiler` members. Determine the cast from the recorded scene as on replay (section 11.2). Omit parts spoken by vacant seats or unclaimed roles. Resolve the remaining text and media descriptions once (section 9). Preserve the other fields. Keep empty `text`, omit empty `alt` and omit `content` when no parts remain. A writer MUST fail if the result exceeds a limit, without saving a partial message.
- **Speakers.** A part uses its own `speaker` if present, otherwise the message's `char`. An explicit `narrator` or the absence of both means narration.
- **Rounds** count player turns on a path. The first player message with content starts round 1. Each subsequent player message with content starts a new round if a model message with content intervened. System messages and messages without content never divide turns. Before the first turn the round is 0. A message counts its own turn. A condition for a reply sees the parent's round.

### 11.2 Players and cast

- `scene.players` names the characters people play, in order. A player can bring a character in the header, claim a reserved role or take over an ordinary character. Playing a character and being present are independent.
- Keep scenario order, omitting vacant seats and unclaimed roles. A header character fills the seat with its ID the first time the path puts it in `scene.players` or `scene.present`. Only `scene.players` claims a reserved role.
- Append characters outside the scenario cast when either list first names them, in list order, players first within a message. An ID with no character definition stays in the recorded scene but adds no cast member. Neither a part's speaker nor a message's `char` adds anyone. Once in the cast, a character stays on that path even after leaving both lists.
- A vacant seat or unclaimed role renders as its ID. So does a header character outside the cast. A later appearance, including on another branch, cannot supply a name earlier.
- Writers MUST use fresh IDs unless filling a seat or deliberately replacing a definition. A header character or world replaces the story definition of the same kind and ID in full. After world replacement, header locations replace story locations by ID across all remaining worlds.

### 11.3 Session entries

Each message updates the entries on its path, starting at that message.

1. `drop` ends the named entries (section 2.4), even when an owner is outside the cast or an entry is inactive.
2. `entries` adds entries owned by `session`, in the order given. Adding an ID again replaces the previous entry. Session entries are in order of last addition, so a replacement goes last.

### 11.4 Hidden messages

A `hidden` message stays on the path and counts for state, entries, turns, time and `{{player}}`. It is omitted from history (section 7.3). Nobody, including its speakers and the narrator, knows its parts.

### 11.5 Knowledge

Except on a hidden message, a part is known to its speaker, the narrator and its witnesses. By default the witnesses are the characters in `scene.present` after the message's `set`. A part's `knownBy` replaces only the witnesses (section 7.4).

### 11.6 A session and its story

A session stands on its own. Its optional `story` records the story's ID, name and version as available when last played. An ID identifies a story across edits. Bundle the exact story to retain its defaults.

- Read even a session whose scenario or opening is missing. With no scenario, start with an empty scenario cast, no scenario variables or entries and only the header's worlds in use. An unknown ID renders as written.
- Keep all recorded writes, even for absent variables or incompatible values (section 8.6). Dropping an absent entry has no effect.
- A condition that no longer type-checks against the story and session being read is false. This includes one that names a missing variable, such as one lost when a header replaces its owner.

---

# Part III: Interchange

## 12. Files and packaging

### 12.1 Forms

| Form | Extension | Contents |
| --- | --- | --- |
| Story file | `.troupe.json` | One story |
| Story package | `.troupe` | A ZIP with `story.json` and no `session.jsonl` |
| Session file | `.troupe-session.jsonl` | One session |
| Session package | `.troupe-session` | A ZIP with `session.jsonl` and optionally its `story.json` |

The documents at the root determine the package's form regardless of its extension. A ZIP with both documents is a session package.

### 12.2 Files

Image sources appear in a story's `cover`, a character's `avatar` and `images[].src`, and a location's `image`. A media part's `src` matches its `type`. Its optional `alt` describes the content.

A source is a `data:<media type>;base64,<payload>` URI or, in a package only, a path from its root (section 12.3). Media types are lowercase. Audio and video paths end in the corresponding extension, ignoring ASCII case.

| Kind | Formats | Media types | Path extensions |
| --- | --- | --- | --- |
| Image | PNG, JPEG, WebP, AVIF, GIF | `image/png`, `image/jpeg`, `image/webp`, `image/avif`, `image/gif` | Unrestricted |
| Audio | MP3, M4A, Ogg, WAV | `audio/mpeg`, `audio/mp4`, `audio/ogg`, `audio/wav` | `.mp3`, `.m4a`, `.ogg`, `.wav` |
| Video | MP4, WebM | `video/mp4`, `video/webm` | `.mp4`, `.webm` |

Readers check the declaration only. On a rewrite, writers MUST preserve the bytes of media they keep, even if they cannot play them.

### 12.3 Packages

- Read only the entries listed in the central directory found from the last end of central directory record. Each local header MUST give the same name bytes as its directory entry. Neither may have a Unicode Path extra field (0x7075).
- No entry has an absolute path, a `..` segment or a backslash, is a symbolic link, is encrypted, uses a compression method other than store or deflate, or has data that doesn't decompress to its recorded size and CRC-32. Ignoring ASCII case, names are unique and no file has the name of a directory, even an implicit one. Thus `a` can't be beside `A`, `A/` or `A/b`.
- Package files are the entries whose names match `^[A-Za-z0-9_-][A-Za-z0-9._-]*(/[A-Za-z0-9_-][A-Za-z0-9._-]*)*$` in at most 255 bytes. Directory entries (names ending in `/`) and other entries outside this grammar still obey the ZIP rules above.
- Look up documents and media by exact name. Every media path must name a file in the package.
- A session uses the packaged story when present, even if the header omits `story`. When both a session's `story.id` and the packaged story's `id` are present, they MUST agree.
- Readers ignore unreferenced files other than the root documents. On a rewrite, writers MUST keep those files under the same names with the same bytes, except for files of extensions they implement.

---

## 13. Extensions and versioning

- **Extensions.** An `ext` member names an extension, for example `org.example.voices`. Names match `^[a-z0-9][a-z0-9.-]{0,63}$`. A reversed domain prefix helps avoid collisions. The prefix `troupe.` is reserved. Writers add their own data only in `ext`.
- **Versions** are `major.minor`, two integers without leading zeros. Compare each as an integer, so `0.10` follows `0.9`. Before 1.0, readers accept only their own version. From 1.0, readers accept their own and earlier minors of the same major, try newer minors as below and reject other majors.
- **Unknown fields** fail the schema except in a newer minor of the same major. For that minor, ignore properties absent from the reader's definition of the object and check everything else as for the reader's version. Map keys are data. A field defined on any part is known on all parts. A text part with `src` and a part of unknown type both fail. If any check fails, reject the document as unsupported or invalid (section 15.3).
- **Saving.** Write the writer's version or the document's, whichever is higher. On each object kept, preserve as JSON values all unknown fields and every `ext` member the writer doesn't implement. This preserves the data even across a rename but cannot update references inside it.
- **From 1.0**, a minor revision MUST preserve the meaning of earlier files. New fields MUST be safe to ignore. A feature that requires a new interpretation, such as a different audience or state rule, MUST use a form older readers reject. A new macro must be safe to read as literal text under the earlier scanner (section 9), including any substitutions that scanner recognizes inside it.

---

## 14. Security and limits

Anyone with a file can read all of it, including spoilers, the session note and every branch. External links in Markdown are for people. Readers MUST NOT fetch external resources to read a story or session, including resources referenced in Markdown or raw HTML.

Count encoded bytes for files and Unicode code points after JSON unescaping for strings. A session's size includes line endings. A line's size excludes its ending.

| Input | Limit |
| --- | --- |
| Story or one session line | 32 MiB |
| Session | 256 MiB |
| ZIP entries / packed bytes / total unpacked bytes | 10,000 / 544 MiB / 512 MiB |
| JSON nesting, counting objects and arrays from 1 at the outside | 64 |

The following limits apply to defined fields, including defaults and recorded values. They exclude extension data and unknown fields. A tighter bound in a schema still applies.

| Item | Limit |
| --- | --- |
| Text where macros resolve (section 9), `about`, `note` or a session entry's text | 100,000 characters |
| `text` or `alt` of a saved message part | 200,000 characters |
| Condition, string in a state value (including a set member) or inventory key | 4,000 characters |
| Other strings, including label keys, except media sources (section 12.2) | 1,000 characters |
| Scenarios in a story or openings in a scenario | 100 |
| Characters or worlds per document, members per set or keys per inventory | 256 |
| Entries / variables / locations in a story or session header, across all owners | 10,000 / 1,000 / 1,000 |
| Entries added by messages in a session, counting replacements and all branches | 100,000 |
| Items per other list | 1,000 |

Grouping parentheses and `!` in a condition nest at most 32 deep in total (section 10.2).

---

## 15. Conformance

### 15.1 Requirements

A **conforming file** passes every check of section 15.3 for its version. A **conforming writer** follows the writing rules and saves only files that pass its checks under sections 13 and 15.3.

### 15.2 Readers

- A **story reader** accepts every story file and story package that passes the checks for that reader (sections 13 and 15.3) and gives the fields it knows their defined meaning. It MUST distinguish a session package from a story package even if both contain a story.
- A **session reader** also accepts session files and session packages on the same terms.

### 15.3 Checks

For a package, check the archive first, then each recognized document independently. A session may refer to objects absent from the story (section 11.6). Check agreement of story IDs when both documents in a package pass.

Read the story or session header as I-JSON within the input limits of section 14. Count the entire file for its byte limit. Reject an unsupported version before checking the kind, fields or later lines. A missing or malformed version fails the schema. For a newer minor being tried under section 13, report any failure after identifying the version as `UNSUPPORTED_OR_INVALID`.

A reporting limit MUST NOT cut short the checks for `UNREADABLE`, `UNSUPPORTED_VERSION` or `UNSUPPORTED_OR_INVALID`. If one applies anywhere in a document, that code and its location are the complete report for that document.

Otherwise, report each independent failure with its code and location. A single mistake needs only one diagnosis, such as the invalid ID itself when it also fails to resolve.

When a member name fails its schema, report `SCHEMA` at that member. Count the whole member as one failure. A reader MAY omit diagnostics within its value. Failures in other members remain independent.

After reporting 1,000 independent failures in one document, a reader MAY stop checking or reporting further failures in that document. It MUST then mark that report as possibly incomplete, separately from the failure codes. Such a report need not include every distinct code.

| Code | Check |
| --- | --- |
| `UNREADABLE` | The input is I-JSON or a session of I-JSON lines, has the expected `kind`, meets the input limits and follows the package rules, including use of paths only inside a package (sections 2.2, 11, 12.1, 12.3 and 14) |
| `UNSUPPORTED_VERSION` | The version is one the reader accepts or tries (section 13) |
| `UNSUPPORTED_OR_INVALID` | A newer minor passes the reader's checks after ignoring unknown fields |
| `SCHEMA` | The document validates against its schemas, including media declarations, with `format` asserted and meets the field and collection limits of section 14, including totals across objects |
| `DUPLICATE_ID` | IDs are unique (section 2.3) |
| `UNKNOWN_REFERENCE` | References resolve as specified below |
| `INVALID_VALUE` | Bounds and authored values satisfy sections 8.1 and 8.5 |
| `CONDITION_ERROR` | Each condition parses, type-checks and meets the nesting limit (sections 10.2 and 14) |
| `INVALID_MACRO` | Reserved macro forms in resolving text follow section 9 |

An invalid ID in a state key or entry reference (section 2.4) is a `SCHEMA` failure. The following rules govern which references must resolve.

- In a story, a cast's `character` names a story character and `worlds` names story worlds. Character IDs in audiences, speakers, examples, `scene.present`, `initialFor` and character values name story characters or seats in any cast, default casts included. The special speakers and audiences of sections 4, 7.4 and 11 and the empty character value need no definition.
- An opening's state keys follow section 8.5. A nonempty opening location and each story location's parent name story locations. Locations have no parent cycle within a story or within a session header.
- In a session, `parent` names an earlier message and `head` names a message.

---

## Appendix A: JSON Schemas

The JSON Schema 2020-12 files are normative for structure. Each `$id` names the schema and its minor version, and is where the schema is published, such as `https://docs.troupes.ai/schema/0.16/story.schema.json`.

| File | Validates |
| --- | --- |
| [`story.schema.json`](../schemas/story.schema.json) | A story, and the definitions the other schemas share |
| [`session-header.schema.json`](../schemas/session-header.schema.json) | The first line of a session |
| [`message.schema.json`](../schemas/message.schema.json) | Every later line of a session: a message |

---

## Appendix B: Examples

### B.1 A companion with lore

A starship engineer with lore, a style rule, a secret and three openings. The third sets up a scene for the model to write.

```json
{
  "troupe": "0.16",
  "kind": "story",
  "characters": [
    {
      "id": "mira",
      "name": "Mira",
      "description": "A sarcastic starship engineer who talks to engines more kindly than to people.",
      "entries": [
        { "id": "style", "position": "system", "text": "Write Mira's replies in first person, short and dry." },
        { "id": "ship", "knownBy": "everyone", "keywords": ["Kestrel", "ship"], "text": "The Kestrel is a patched-up freighter Mira has kept flying for nine years." },
        { "id": "sister", "keywords": ["sister", "Juna"], "text": "Mira's sister Juna went missing near the Veil two years ago." },
        { "id": "debt", "text": "Mira owes the Corvane syndicate more than the Kestrel is worth." }
      ]
    }
  ],
  "scenarios": [
    {
      "id": "kestrel",
      "openings": [
        { "id": "docked", "content": [{ "speaker": "mira", "text": "*She doesn't look up from the reactor.* If you're here about the noise, it's supposed to sound like that." }] },
        { "id": "adrift", "content": [{ "text": "The lights flicker. Somewhere aft, something groans." }, { "speaker": "mira", "text": "Good news: we're alive. Bad news: everything else." }] },
        { "id": "shore_leave", "name": "Shore leave" }
      ],
      "entries": [
        { "id": "shore", "position": "system", "when": "opening == 'shore_leave' && round == 0", "text": "Open on shore leave: Mira and {{player}} at a crowded spaceport bar." }
      ]
    }
  ]
}
```

### B.2 A story: The Lantern Heist

Two thieves hired by the player to steal a duke's storm lantern before the twelfth bell. The session package holds this `story.json`, its pictures and the `session.jsonl` in Appendix B.3.

```json
{
  "$schema": "https://docs.troupes.ai/schema/0.16/story.schema.json",
  "troupe": "0.16",
  "kind": "story",
  "id": "4b7d2c1e-9a3f-4e8b-b6d0-2f5a8c9e1d37",
  "name": "The Lantern Heist",
  "tagline": "Steal a storm in a bottle before the harbor bells ring twelve.",
  "version": "1.0",
  "authors": ["Sakura"],
  "about": "A heist for one player. CC BY 4.0. Harbor map after an idea by the Tuesday group.",
  "language": "en",
  "tags": ["heist", "fantasy", "ensemble"],
  "rating": "general",
  "warnings": [],
  "cover": "cover.webp",

  "characters": [
    {
      "id": "elena",
      "name": "Elena",
      "aliases": ["Elena Voss", "the Cartographer"],
      "description": "## Appearance\nTall woman in her forties, ink-stained fingers, a waxed oilskin coat.\n\n## Personality\nCalm, exacting, dry humor. Distrusts improvisation and anyone who rushes.\n\n## Background\nA former royal surveyor, dismissed after mapping a vault she later robbed.",
      "summary": "A meticulous thief who plans every job down to the bell.",
      "examples": [
        [
          { "speaker": "player", "text": "Can we just go?" },
          { "speaker": "char", "text": "Three doors, two guards, one chance. No." }
        ]
      ],
      "variables": [
        {
          "id": "key_revealed", "type": "bool", "oneWay": true,
          "description": "Elena has told the crew she has the vault's master key."
        }
      ],
      "entries": [
        { "id": "master_key", "text": "Elena still has the surveyor's master key to the Duke's vault, and hasn't told anyone." }
      ],
      "avatar": "elena.webp"
    },
    {
      "id": "kai",
      "name": "Kai",
      "description": "A wiry, sun-browned acrobat in a patched red jacket who talks too much and owes everyone money. Reckless, warm, quick to joke and quicker to run.",
      "summary": "A reckless acrobat with debts and a quick grin.",
      "variables": [
        {
          "id": "nerve", "type": "int", "min": 0, "max": 3, "maxStep": 1,
          "description": "How close Kai is to losing his nerve and running: 0 is steady, 3 is about to bolt."
        },
        {
          "id": "confessed", "type": "bool", "oneWay": true,
          "description": "Kai has confessed the Duke's deal to the crew."
        }
      ],
      "entries": [
        { "id": "voice", "depth": 4, "text": "{{char}} calls people 'boss' and talks in quick, joking bursts." },
        { "id": "deal", "text": "The Duke paid Kai to lead the crew into a trap at the vault door. He is starting to regret it." },
        { "id": "rattled", "when": "own.nerve >= 2", "text": "{{char}} is rattled: he jokes too fast and keeps looking for exits." }
      ],
      "avatar": "kai.webp",
      "images": [{ "src": "kai-guard.webp", "tags": ["nervous", "guard uniform"] }]
    }
  ],

  "worlds": [
    {
      "id": "veyra",
      "name": "Port Veyra",
      "description": "A storm-battered harbor city ruled by a Duke whose lantern is said to calm the sea.",
      "locations": [
        { "id": "manor", "name": "The Duke's manor" },
        { "id": "rooftops", "name": "Manor rooftops", "parent": "manor" },
        { "id": "vault", "name": "Lantern vault", "description": "A half-flooded cellar.", "parent": "manor" }
      ],
      "entries": [
        { "id": "storm_lantern", "keywords": ["lantern"], "priority": 80, "text": "The lantern holds a captured storm. If its glass cracks, the harbor floods within the hour." },
        { "id": "guards", "when": "'manor' in scene.within", "text": "Guards walk the manor in pairs and change shifts at every bell." }
      ]
    }
  ],

  "scenarios": [
    {
      "id": "heist",
      "premise": "Port Veyra, the night of the Tide Festival. {{player}} has hired two thieves to steal the Duke's storm lantern before the harbor bells ring twelve.",
      "briefing": "You are the crew's boss. Elena plans; Kai improvises. Someone in this crew is not what they seem.",
      "cast": [
        { "seat": "boss", "notes": "The crew's boss, who hired them both." },
        { "character": "elena" },
        { "character": "kai", "notes": "Tonight Kai is jumpy and keeps glancing toward the harbor." }
      ],
      "variables": [
        {
          "id": "bell", "type": "int", "initial": 6, "min": 6, "max": 12,
          "description": "The last harbor bell that has rung tonight. Goes up by one when about an hour of story time passes.",
          "maxStep": 2, "oneWay": true
        },
        {
          "id": "trust", "type": "int", "per": "cast", "initial": 50, "initialFor": { "elena": 70, "kai": 40 }, "min": 0, "max": 100,
          "description": "How much this character trusts {{player}}, from 0 to 100. Rises when promises are kept or risks are shared; falls on lies and reckless orders.",
          "maxStep": 20, "spoiler": true
        },
        {
          "id": "approach", "name": "Plan", "type": "enum", "values": ["quiet", "loud"],
          "labels": { "quiet": "Slip in unseen", "loud": "Make a scene and grab it" },
          "description": "How {{player}} wants the job done.",
          "by": ["player"]
        }
      ],
      "entries": [
        { "id": "style", "position": "system", "text": "Write in second person, present tense. Keep scenes tense and end each reply on a choice for {{player}}." },
        { "id": "clock", "text": "The last bell to ring was the {{state.bell}}th. The plan: {{state.approach}}." },
        { "id": "late", "position": "system", "when": "state.bell >= 10", "text": "Time is short. Every exchange should cost the crew something." },
        { "id": "twelfth", "position": "system", "when": "state.bell >= 12", "text": "The twelfth bell has rung and the harbor gates are shut. Bring the story to its end." },
        { "id": "patrol", "when": "scene.location == 'rooftops'", "chance": 30, "text": "A guard patrol passes below, {{random::laughing::calling for {{player}}}}." },
        { "id": "key_known", "when": "characters.elena.key_revealed", "text": "Elena has the surveyor's master key to the vault." },
        { "id": "betrayed", "knownBy": ["elena"], "when": "characters.kai.confessed", "text": "Elena knows Kai meant to lead the crew into the Duke's trap. She is furious with him." },
        { "id": "confess", "knownBy": ["kai"], "depth": 2, "when": "state.trust.kai >= 80", "text": "Kai trusts {{player}} enough to confess the Duke's deal to the crew if asked directly." }
      ],
      "openings": [
        {
          "id": "rooftop_briefing",
          "name": "Rooftop briefing",
          "set": { "scene.location": "rooftops" },
          "content": [
            { "text": "Rain hammers the slate roofs above the Duke's manor." },
            { "speaker": "elena", "text": "*Elena unrolls a soaked map.* Two guards on the east stair. We go at the eighth bell." },
            { "speaker": "kai", "text": "Or we go now, while they're drunk. *He grins at {{player}}.* Your call, boss." }
          ]
        },
        {
          "id": "caught",
          "name": "Already caught",
          "set": { "scene.location": "vault", "scene.present": ["elena"], "state.bell": 11 },
          "content": [
            { "text": "Water laps at your knees. The vault door has slammed shut behind you, and Kai is nowhere to be seen." },
            { "speaker": "elena", "text": "He was supposed to hold that door. *She doesn't look surprised.*" }
          ]
        }
      ]
    }
  ]
}
```

### B.3 Session

```text
{"troupe":"0.16","kind":"session","id":"fa5ca2c0-f8d4-4174-a818-e1b9d223f202","story":{"id":"4b7d2c1e-9a3f-4e8b-b6d0-2f5a8c9e1d37","name":"The Lantern Heist","version":"1.0"},"scenario":"heist","characters":[{"id":"boss","name":"Mara","description":"A retired smuggler with a debt to settle."}],"head":"4"}
{"id":"1","opening":"rooftop_briefing","from":"system","content":[{"text":"Rain hammers the slate roofs above the Duke's manor."},{"speaker":"elena","text":"*Elena unrolls a soaked map.* Two guards on the east stair. We go at the eighth bell."},{"speaker":"kai","text":"Or we go now, while they're drunk. *He grins at Mara.* Your call, boss."}],"set":{"scene.location":"rooftops","scene.present":["boss","elena","kai"],"scene.players":["boss"]}}
{"id":"2","parent":"1","from":"player","char":"boss","at":"2026-10-17T21:04:00+02:00","content":[{"text":"We wait for the eighth bell. Kai, you take the east stair."}],"set":{"state.approach":"quiet"}}
{"id":"3","parent":"2","from":"model","char":"kai","content":[{"text":"East stair. Sure. *He's gone before anyone can stop him.*"}],"set":{"scene.present":["boss","elena"],"characters.kai.nerve":1}}
{"id":"4","parent":"2","from":"model","char":"kai","content":[{"speaker":"narrator","text":"The seventh bell rolls across the harbor."},{"text":"*Kai hesitates, then nods.* Fine. Your plan, boss. For once."},{"knownBy":["kai"],"text":"*If the Duke's men are early, this ends badly for all of us.*"}],"entries":[{"id":"stair","knownBy":["kai"],"text":"Mara gave Kai the east stair, the post closest to the Duke's trap."}],"set":{"state.bell":7,"state.trust.kai":50}}
```

---

## Appendix C: Design decisions

| Decision | Instead of | Why |
| --- | --- | --- |
| Content and state; no rules engine | Events, triggers, computed and derived values, dice | Sessions record every change, so reading one never runs rules. When state changes is the app's, and models update state from its description. |
| One `Entry` for lore, instructions, secrets, goals, notes and memories | A type for each | One shape, one thing to learn. |
| Keywords with edge stars and `hit()` | Regular expressions and match modes | Readers agree on word boundaries and need no shared regex dialect. |
| An entry's `keywords` | `keys`, `triggers` | `key` already names state keys and keyed variables' keys, and SillyTavern's Triggers choose generation types. |
| Owner-scoped variables, `own` | One shared namespace | Characters and worlds stay self-contained when combined. |
| `player` and `{{player}}` for the player's character being answered | `user`, SillyTavern's name | It is a character, not an app's user. |
| Openings only in scenarios | Openings on characters too | Characters stay reusable in any story; a companion costs one small scenario, and there is one place to look. |
| Openings as roots | A single root and header start values | Alternative first messages, and starting values recorded like any change. |
| Declared, typed variables | Free-form state | Every app knows what values mean. |
| Integers for numeric state | Decimals too | Integer arithmetic and display agree in every language; a scale such as 0–100 covers fractions. |
| Absolute changes, recorded | JSON Patch, or recomputing | Replay needs no evaluation, from any channel. |
| State keys written as state is read | A separate spelling for writes | Each value has one full name, the same in conditions, macros, openings and changes. |
| A schema of files, not of how apps play them | A second document fixing prompt assembly, entry selection, context strategy and model output | A reader needs only the meaning of what is stored; how an app writes prompts and calls models is its own, and can improve without a new version. |
| No message summaries or pinned messages | Fields for an app's context strategy | Apps fit long sessions into a model's context their own way; a memory is a session entry. |
| A story for the document of characters, worlds and scenarios | A bundle | A bundle reads as a container of files, which is what the package is, and people already call what they publish a story. |
| Valid files, not repair | Rules for reading broken files leniently | A file either conforms or fails a check with a code; what an app does with a broken file is its own. |
| Readers accept every conforming file of their level and read it as defined, at one of two levels | No duty on readers; every reader reading sessions | A file that conforms opens with the same meaning in every app that reads its kind; an app that only edits or plays stories conforms without reading another app's sessions. |
| Record the scene and explicit writes | Freeze every default at the root | Untouched values follow the story. Recording every cast key could multiply a single declaration across the entire cast. |
| Players and presence on each path | One player list for the session | A later arrival cannot become a witness on an earlier branch. |
| Character entries private by default | Shared by default | An author can share a fact later. An accidental disclosure cannot be taken back. |
| Literal messages, including the opening | Expanding a saved opening again | Replaying a message preserves what was said, even if names or defaults change. |
| Count player turns | Count individual messages | A conversation advances at the same pace when several players answer together. |
| Draw once per round | Draw for each reply | Characters responding to the same event can agree on what happened. |
| Timestamps keep their offset | UTC only, or a time zone name | `hour` and `weekday` read the writer's local time without a time zone database. |
| An absent `rating` or `warnings` says nothing; `warnings: []` says no warning applies | Absent meaning `general` or no warnings; `"None"` as a warning | A missing label can't vouch for a story, and apps can't read "none" reliably from free text. |
| Copies credited in `about` | Live cross-story references, structured provenance | People write attribution as they like. |
| Story identity across revisions | Content hashes or version pins | A session stays associated with the story as the author revises it. |
| No authorship, model, reasoning or tool fields | Message `author` and `model`, provider transcripts | No rule reads them; apps keep such data in `ext`. |
| Media travel with the file | Remote assets | Stories and sessions keep their media even if a host changes or removes them. |
| No image-embedded form | Stories hidden in PNG chunks for image hosts | Hosts strip the chunks, and a package or story file already carries a story with its images. |
| No executable code | Scripts in cards | Scripts in shared cards can steal API keys. |
| No text transforms | Regex scripts that rewrite text | Most build HTML, fix one model's quirks, or display stats that state now covers. |
| Sessions as an exchange snapshot | Prescribing storage, or an append-only log of edits | Apps keep their own databases; sessions still move intact between session readers. |
| Separate story and session packages | Sessions inside a story package | Publishing a story need never include a session. Root documents identify the package even after a rename. |
| Writers leave out empty optional fields | Allowing `""` and `[]` anywhere | Two writers of the same story produce the same fields. |
| Limits on input and expansion | A file size cap alone | A short text can repeat a large inventory thousands of times. |
| Ignore unfamiliar fields only in newer minors | Accept them everywhere | A misspelled audience can disclose a secret. A newer file can still travel through an older editor without losing fields. |
| A small expression grammar | A general language with exceptions | Readers need only the operators that test story state, with explicit rules for missing values. |

---

## Appendix D: References

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174): requirement keywords
- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259), [RFC 7493](https://www.rfc-editor.org/rfc/rfc7493): JSON and I-JSON; [JSON Lines](https://jsonlines.org/)
- [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339): timestamps; [BCP 47](https://www.rfc-editor.org/info/bcp47)
- [JSON Schema 2020-12](https://json-schema.org/draft/2020-12); [CommonMark 0.31.2](https://spec.commonmark.org/0.31.2/)
- [Unicode](https://www.unicode.org/versions/latest/), including its [case folding data](https://www.unicode.org/Public/UCD/latest/ucd/CaseFolding.txt)
- [PKWARE APPNOTE](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)
