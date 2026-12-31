# Troupe beginner's guide

This guide teaches Troupe by building one story: a heist with two thieves, a storm in a lantern, and a clock that runs out at the twelfth bell. It is for people writing their first Troupe files, including people who have written character cards before. No programming is needed.

The guide is informative; [Troupe Format](../spec/format.md) is the normative document.

1. [How AI roleplay works](#1-how-ai-roleplay-works)
2. [A first story](#2-a-first-story)
3. [Lore that appears when it matters](#3-lore-that-appears-when-it-matters)
4. [A world and a second character](#4-a-world-and-a-second-character)
5. [Secrets](#5-secrets)
6. [Keeping score](#6-keeping-score)
7. [Making things happen](#7-making-things-happen)
8. [Sessions](#8-sessions)
9. [Companions who remember](#9-companions-who-remember)
10. [Coming from Character Card V2/V3](#10-coming-from-character-card-v2v3)
11. [Where next](#11-where-next)

## 1. How AI roleplay works

In AI roleplay, a person chats with characters played by a language model: a companion who remembers your day, a crew of thieves, a game master running a dungeon. The person writes as their own character, and the model writes everyone else.

A model has no memory of its own. Each time it replies, it reads what it needs: standing instructions, the characters, background facts that matter right now, and the recent conversation. It reads only a limited amount of text at once, so background facts come in when they become relevant.

So a roleplay file mostly says what the model should read, and when. A Troupe file declares it; how each app puts it in front of a model is up to the app.

A Character Card V2 or V3 file describes one character, its greetings and a lorebook of facts with keywords. Troupe can bring a whole cast together, keep track of who knows each secret and record what changes in play.

## 2. A first story

This is a complete Troupe file. It holds one character and one way to start playing with her:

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

- **`troupe`** is the version of the format, and **`kind`** says the file is a **story**: the document an author publishes, holding characters, worlds and scenarios.
- **`id`** is the short name other parts of the file use for Elena. IDs start with a lowercase letter and use only `a–z`, `0–9` and `_`.
- **`description`** says what others know about her, such as looks, personality and background. Save secrets for entries (chapter 5).
- A **scenario** is what people play. Each of its **openings** is a first message. Give a scenario several, and each is an alternative start.
- **`content`** is a list of parts. In an opening, a part with a character's ID as `speaker` is that character's line. A part without a speaker is narration. Put actions in italics in the speaker's own part, as in `"*She doesn't look up.* You're late."`

The default cast is one **seat** named `you` for a **player**, a person playing, plus every story character. A player brings their own character to the seat. In this guide, that's Mara, a retired smuggler.

Text can name people with **macros**. `{{player}}` is the player's character and `{{char}}` the character the text belongs to, so an opening can say `"You're late, {{player}}."` and work for every player.

## 3. Lore that appears when it matters

An **entry** is any piece of text the model should read when its conditions hold. Lore, standing rules, style reminders, secrets, goals and memories are all entries, with the same shape wherever they live. Here Elena gets two:

```json
{
  "troupe": "0.16",
  "kind": "story",
  "characters": [
    {
      "id": "elena",
      "name": "Elena Voss",
      "description": "A meticulous thief and mapmaker. Calm, exacting, dry humor.",
      "entries": [
        { "id": "style", "position": "system", "text": "Keep Elena's replies short, precise and dry." },
        { "id": "survey", "keywords": ["vault", "survey"], "text": "Elena mapped the Duke's vault as a royal surveyor, before she was dismissed." }
      ]
    }
  ],
  "scenarios": [
    { "id": "workshop", "openings": [{ "id": "late", "content": [{ "speaker": "elena", "text": "You're late, {{player}}. Sit down, and don't touch the maps." }] }] }
  ]
}
```

An entry can be active only for someone who knows it (chapter 5).

- **Without `keywords` or `retrievable`**, the entry needs no trigger. Rules, secrets and goals are often written this way.
- **With `keywords`**, it activates on a match in the current or previous round. The first player message with content starts **round** 1. If Mara sends three messages before Elena replies, that's one round. When Mara writes again after the reply, another starts. State edits alone never start a round.
- **With `when`**, a condition must hold too, such as "only after the tenth bell" (chapter 6).
- **With `retrievable`**, the entry activates when retrieved. If it also has keywords, a match activates it too.

Keywords scan up to the last 20 messages with content in those rounds, skipping hidden messages. Each text part the recipient knows counts in full, including the speaker's name. A match stays within one part. Keywords ignore case and normally match whole words. Use `vault` for the word alone, `vault*` for words like "vaulted" too, or `*vault*` for a match anywhere. Slashes are literal.

Search treats `Ｋａｉ` like `Kai` and `²` like `2`. In some scripts a keyword can match inside a longer word. Both `Kai` in `Kaiは` and `本` in `日本語` match (Format 7.2).

Suppose Mara has just asked "Is the vault still where you drew it?" and Elena is about to answer.

| Entry | Active? | Why |
| --- | --- | --- |
| `style` | yes | It needs neither a keyword nor retrieval. |
| `survey` | yes | Mara said "vault" this round. |

Two rounds later, if nobody has said "vault" or "survey" again, `survey` is no longer active.

**`position`** puts an entry among standing directions (`"system"`) or background information (`"context"`, the default). **`depth`** instead places an entry inside the conversation, that many messages from its end.

## 4. A world and a second character

A heist needs a city, a target and a crew. A **world** is a setting that scenarios share, with its own locations and entries. Kai is the second thief. The scenario now has a premise, a cast and two openings:

```json
{
  "troupe": "0.16",
  "kind": "story",
  "name": "The Lantern Heist",
  "characters": [
    {
      "id": "elena",
      "name": "Elena",
      "description": "A meticulous thief and mapmaker. Calm, exacting, dry humor. Distrusts improvisation.",
      "summary": "A meticulous thief who plans every job down to the bell."
    },
    {
      "id": "kai",
      "name": "Kai",
      "description": "A wiry acrobat in a patched red jacket who talks too much and owes everyone money. Reckless, warm, quick to joke and quicker to run.",
      "summary": "A reckless acrobat with debts and a quick grin."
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
        { "id": "storm_lantern", "keywords": ["lantern"], "priority": 80, "text": "The lantern holds a captured storm. If its glass cracks, the harbor floods within the hour." }
      ]
    }
  ],
  "scenarios": [
    {
      "id": "heist",
      "premise": "Port Veyra, the night of the Tide Festival. {{player}} has hired two thieves to steal the Duke's storm lantern before the harbor bells ring twelve.",
      "briefing": "You are the crew's boss. Elena plans; Kai improvises.",
      "cast": [
        { "seat": "boss", "notes": "The crew's boss, who hired them both." },
        { "character": "elena" },
        { "character": "kai", "notes": "Tonight Kai is jumpy and keeps glancing toward the harbor." }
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
        { "id": "gates", "name": "At the manor gates", "set": { "scene.location": "manor" } }
      ]
    }
  ]
}
```

- **The cast** lists who takes part. Here Mara takes the seat `boss`, so `boss` is her ID in the session. The story can use that ID before it knows her name. The cast's `notes` say what everyone knows about each role in this scenario.
- **`premise`** is the situation. **`briefing`** is for the players, not the model.
- **`set`** in an opening gives starting values, here the location. The location is state: text can name it, and conditions can test it (chapter 6).
- **An opening without `content`**, like `gates`, records the initial scene without any text or media. The model can then write the first lines. A list of these works as a menu of starting points.
- **Presence.** Who is present is state too. Cast members start present unless marked `spoiler`. An opening can set `scene.present` to bring a spoiler onstage or leave others offstage.
- **`priority`** (0 to 100, default 50) tells an app which entries matter most when space runs short. The lantern's danger, at 80, takes precedence over ordinary lore.

## 5. Secrets

Elena still has the surveyor's master key. Kai has taken the Duke's money to lead the crew into a trap. Put each secret in its character's `entries`.

```json
{ "id": "master_key", "text": "Elena still has the surveyor's master key to the Duke's vault, and hasn't told anyone." }
```

```json
{ "id": "deal", "text": "The Duke paid Kai to lead the crew into a trap at the vault door. He is starting to regret it." }
```

By default, only Elena and the narrator know her entries, examples and variables. Everyone knows her `description` and its shorter version, her `summary`. Everyone also knows world and scenario entries by default.

**`knownBy`** changes who knows an entry. A list like `["elena", "boss"]` names all the characters who know it, so include the owner if they know it too. Use `"everyone"` to share a character's entry with the cast. Kai's old gang can still come up after he leaves the room.

```json
{ "id": "gang", "knownBy": "everyone", "keywords": ["Red Hand"], "text": "Kai used to work for the Red Hand." }
```

In the default `characters` mode, each character answers from what they know. For a visible message, the **witness rule** gives each line to its speaker, the narrator and everyone present at the end of the message. A part's `knownBy` replaces the witnesses. The speaker and narrator still know the line.

| Line in the scene | Elena knows it | Kai knows it |
| --- | --- | --- |
| Mara: "Kai, you take the east stair." | yes | yes |
| Kai, thinking: *If the Duke's men are early, this ends badly.* (`knownBy: ["kai"]`) | no | yes |
| Elena to Mara, after Kai has left: "Watch him." | yes | no |

Suppose Elena says "Kai, get out" in front of Mara and Kai leaves in the same message. Set `"scene.present": ["boss", "elena"]` and give the command `"knownBy": ["boss", "kai"]` so Kai hears it too.

In `narrator` mode, the narrator writes the whole scene. In either mode, the narrator knows everything except the parts of hidden messages. An entry with `knownBy: ["narrator"]` keeps a mystery's answer from its suspects. Anyone with the file can still read it.

## 6. Keeping score

The harbor bells keep time in the heist. A **variable** holds a value such as the last bell that rang. Add these to the scenario's `variables`.

```json
{ "id": "bell", "type": "int", "initial": 6, "min": 6, "max": 12, "maxStep": 2, "oneWay": true,
  "description": "The last harbor bell that has rung tonight. Goes up by one when about an hour of story time passes." }
```

```json
{ "id": "trust", "type": "int", "per": "cast", "initial": 50, "initialFor": { "elena": 70, "kai": 40 }, "min": 0, "max": 100,
  "maxStep": 20, "spoiler": true,
  "description": "How much this character trusts {{player}}, from 0 to 100. Rises when promises are kept; falls on lies and reckless orders." }
```

```json
{ "id": "approach", "name": "Plan", "type": "enum", "values": ["quiet", "loud"], "labels": { "quiet": "Slip in unseen", "loud": "Make a scene and grab it" },
  "by": ["player"], "description": "How {{player}} wants the job done." }
```

- **`type`** is `bool`, `int`, `string`, `character` (a character ID or `""` for no one), `enum` (one of `values`) or `set` (a list of distinct strings, such as an inventory). Numeric state uses whole numbers.
- **`name`** is optional. Here "Plan" labels the variable and `approach` is its ID. **`description`** explains what the value means and what moves it.
- **`by`** defaults to `["model"]`. Use `["player"]` for choices like the plan for the job, or `[]` for a value only an opening should set.
- **`min` and `max`** give the bell a range of 6 to 12. Starting values must be in range. **`maxStep`** and **`oneWay`** tell a model that it moves at most 2 in a message and never goes back.
- **`per: "cast"`** keeps one value per character in the cast, read as `state.trust.kai`. `initialFor` gives Elena and Kai their own starting values. Everyone else starts at `initial`.
- **`labels`** name the values for people.
- **`spoiler`** marks the value and its changes as spoilers for players. Characters still know scenario variables.

An opening or message sets a value by its full name. In the full story, the crew can start in the vault with Kai offstage. That opening uses `"set": { "scene.location": "vault", "scene.present": ["elena"], "state.bell": 11 }`. The opening adds each player's character unless that character is marked `spoiler`. A recorded change to Kai's trust uses `"state.trust.kai": 60`.

Write values into an entry to show them in the author's words.

```json
{ "id": "clock", "text": "The last bell to ring was the {{state.bell}}th. The plan: {{state.approach}}." }
```

`approach` renders by its label, so the entry reads "The plan: Slip in unseen." Players can choose before the first message. If they pick `loud`, even an opening that sets `quiet` shows "Make a scene and grab it" wherever it uses `{{state.approach}}`.

In a character's entries, `char` in a condition is that character's ID and `{{char}}` in text is their name. Kai declares `nerve`, an `int` from 0 to 3, in his own `variables`, and his own entries read it as `own.nerve`:

```json
{ "id": "rattled", "when": "own.nerve >= 2", "text": "{{char}} is rattled: he jokes too fast and keeps looking for exits." }
```

A character or world can read only its own variables. Put an entry that depends on both Kai and the clock in the scenario. It can read `characters.kai.nerve` and `state.bell`.

An entry's **condition** (`when`) must be true for it to activate. Combine tests with `&&` (and), `||` (or) and `!` (not).

| Condition | True when |
| --- | --- |
| `state.bell >= 10` | the tenth bell or later has rung |
| `scene.location == 'vault'` | the scene is in the vault |
| `state.trust.kai >= 80 && hour < 6` | Kai trusts the player's character and it is before 6 a.m. where they are |
| `opening == 'gates' && round == 0` | the session started at the manor gates and the player hasn't written yet |
| `hit('glass') && !hit('guard')` | "glass" was mentioned and "guard" wasn't |
| `'kai' in scene.present && size(scene.present) == 2` | Kai has just one person with him |
| `round > 0 && round % 5 == 0` | the round is 5, 10, 15 and so on |

## 7. Making things happen

A Troupe file holds no rules that run. Play moves on when state changes, and entries react to the state.

The description tells the model when to change a value. The bell goes up as story time passes, and trust rises and falls with what the player does. A one-way `bool` can track an event that's hard to test with a formula.

```json
{ "id": "confessed", "type": "bool", "oneWay": true,
  "description": "Kai has confessed the Duke's deal to the crew." }
```

Give this variable to Kai. Even the description of a shared variable would give away his secret. Once Kai confesses, a message can record that fact. Add these entries to the scenario to show how state shapes the story.

```json
{ "id": "twelfth", "position": "system", "when": "state.bell >= 12", "text": "The twelfth bell has rung and the harbor gates are shut. Bring the story to its end." }
```

```json
{ "id": "patrol", "when": "scene.location == 'rooftops'", "chance": 30, "text": "A guard patrol passes below, {{random::laughing::calling for {{player}}}}." }
```

```json
{ "id": "betrayed", "knownBy": ["elena"], "when": "characters.kai.confessed", "text": "Elena knows Kai meant to lead the crew into the Duke's trap. She is furious with him." }
```

- **`twelfth`** is direction: once the twelfth bell rings, it tells the model to end the heist.
- On the rooftops, **`chance`** gives the patrol a 30% chance to activate each round. For half a percent, write `"chance": 0.5`.
- **`random`** chooses what the guards are doing. Elena and Kai get the same choice for the whole round, even on a retry. If the second option wins, the text can read "A guard patrol passes below, calling for Mara."
- **`betrayed`** checks Kai's variable to tell Elena how to react once he confesses.

The full story, with its secrets, variables and entries in place, is [Format Appendix B.2](../spec/format.md#b2-a-story-the-lantern-heist), also in [`examples/lantern-heist/story.json`](../examples/lantern-heist/story.json); its second opening, `caught`, is written out in place of `gates`.

## 8. Sessions

Playing never changes the story. Play is saved as a **session**: a header line naming the scenario, then one message per line. Messages form trees: each opening tried is a root, alternative replies are siblings, and going back to an earlier message to try something else starts a **branch**:

```mermaid
flowchart TD
  O1["Opening: rooftop briefing"] --> P2["Mara: We wait for the eighth bell."]
  P2 --> K3["Kai: East stair. Sure. (he leaves)"]
  P2 --> K4["Kai: Fine. Your plan, boss. (the seventh bell rings)"]
  O2["Opening: at the manor gates"]
```

The root records the scene and each explicit starting value in one `set`. It saves the opening as it reads after the players' choices and the message's own changes. Mara sees her name in place of `{{player}}`. If she types `{{player}}` herself, those braces stay in the conversation.

Each later `set` gives the new values on its branch. In [Format Appendix B.3](../spec/format.md#b3-session) the seventh bell rings in one reply and Kai leaves in the other. On each branch the last value of the right type wins. If a later draft starts Kai's trust at 30, the branch where he leaves gets 30. The other keeps its recorded 50. Keep the original story with the session for an exact replay.

A message with `"char": "kai"` is written as Kai. A part can override that with `speaker`. The seventh bell rings in a part marked `"speaker": "narrator"`.

The header holds Mara's character. **`scene.players`** records whom people play, and **`scene.present`** who is in the room. If a friend takes over Kai on one branch, set `"scene.players": ["boss", "kai"]` there. Kai can still step outside.

A header **`note`** such as "No spiders. Keep the pace slow." gives direction across branches. Anyone with the file can read it.

## 9. Companions who remember

A companion needs only a character and a small scenario, like the first story in chapter 2. What makes a companion feel real is memory.

A variable for closeness goes in the character's own `variables`, so it travels with her into any story:

```json
{ "id": "closeness", "type": "int", "min": 0, "max": 100,
  "description": "How close {{char}} feels to {{player}}." }
```

Her entries can react to it, such as `"when": "own.closeness >= 60"` for an entry in which she teases the player gently. During a session, memories are added as entries on a message, with `retrievable` so each can be recalled when it matters. A session entry needs `knownBy`. Its `title` is optional and its text stays as written.

```json
{ "id": "harbor_wall", "title": "The promise about the harbor wall", "retrievable": true, "knownBy": ["elena"],
  "text": "Elena promised Mara they would walk the harbor wall together on the first dry night." }
```

A memory added on a message holds from there on, on that branch only, so an alternative reply doesn't see it. A later message can end it with `"drop": ["session/harbor_wall"]`.

## 10. Coming from Character Card V2/V3

A V2/V3 card becomes a story with one character and a scenario. Greetings become alternative openings and the scenario text becomes the `premise`. The system prompt, post-history instructions and lorebook become entries. Use `hit()` in `when` for secondary keys. A SillyTavern chat file becomes a session, with alternative replies as siblings. [Character Card V2/V3 and Troupe](character-cards.md) maps each field on import, and back where it can.

## 11. Where next

- [The authoring guide](authoring.md) has patterns for goals and arcs, relationships, inventories, companions, time awareness and casts from several stories.
- [The authoring brief](authoring-brief.md) is one page to give an LLM that writes Troupe files.
- [Troupe Format](../spec/format.md) lists every field: Part I covers stories, and Part II sessions.
- [`examples/`](../examples/) holds the spec's examples as files, and [`schemas/story.schema.json`](../schemas/story.schema.json) lets editors check a story as you write it.
