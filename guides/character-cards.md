# Character Card V2/V3 and Troupe

This guide maps [Character Card V2](https://github.com/malfoyslastname/character-card-spec-v2/blob/main/spec_v2.md) and [V3](https://github.com/kwaroran/character-card-spec-v3/blob/main/SPEC_V3.md) cards to Troupe and back, for importers and exporters. It is informative; [Troupe Format](../spec/format.md) is normative.

## Importing Character Card V2/V3

Each card becomes a story with one character and a scenario `main` that holds its openings. Card data with no Troupe field is kept in the `ext` of the object it belongs to, under a name such as `org.example.card` (Format 13).

Before combining cards, move secrets out of each `description` into that character's entries. Other characters know the description even when there is a `summary`. Character entries default to the character and the narrator. Use `knownBy: "everyone"` only for lore the cast should share (Format 7.4).

| Source | Troupe |
| --- | --- |
| `name`, `nickname` | `name` (the nickname if set), the other in `aliases` |
| `description`, `personality` | `description`, with personality under `## Personality` |
| `first_mes`, `alternate_greetings` | The scenario's `openings` `greeting_1`, `greeting_2`, … |
| `scenario` | The scenario's `premise` |
| `group_only_greetings` | Openings of a second scenario, `ensemble`, whose cast the author completes |
| `mes_example` | `examples`, split at `<START>` and parsed by speaker |
| `system_prompt` | A character entry with `position: "system"`. Drop `{{original}}` |
| `post_history_instructions` | A character entry with `depth: 0`. Drop `{{original}}` |
| `extensions.depth_prompt` | A character entry with its `depth`. Drop the role |
| `extensions.talkativeness` | `ext` |
| `creator_notes`, `tags`, `creator`, `character_version` | The scenario's `briefing`; the story's `tags`, `authors`, `version` |
| `source` | Links in `about` |
| Portraits and backgrounds in `assets` | Use `avatar` for the main icon, `images` for alternate portraits with descriptive tags and a location's `image` for its background. Keep unmapped assets in `ext` |
| Attachments in greetings or messages | Use `image`, `audio` or `video` parts. Embed each asset or include it in the package (Format 12.2). If only a link is available, keep it in `ext` |
| Lorebook entries | Character entries. For a shared book, use a world named after the book and check each entry's audience |
| `keys`; `constant` or `@@activate`; `enabled: false` or `@@dont_activate` without `@@activate` | Map keys to `keywords`. For `constant` or `@@activate`, omit both `keywords` and `retrievable`. Mark disabled entries `disabled`, as well as entries without keys that are neither constant, vectorized nor marked `@@activate` |
| Regex keys, literal leading or trailing stars in primary or secondary keys, `case_sensitive`, `match_whole_words: false` | Convert only equivalent matches. For a case-insensitive substring, use `*word*` if the folding rules agree (Format 7.2). Slashes are literal. Preserve unsupported tests in `ext`, disable the entry and flag it for review. Dropping the last key can make lore unconditional |
| Nonempty `secondary_keys` AND ANY / NOT ANY / AND ALL / NOT ALL, `@@additional_keys`, `@@exclude_keys` | `when` with `hit()`: `hit('a') \|\| hit('b')`, `!hit('a') && !hit('b')`, `hit('a') && hit('b')`, `!(hit('a') && hit('b'))` |
| `insertion_order` | the entry's place in `entries` |
| `priority` | `priority`, rescaled to 0–100 |
| Position before/after character | `"context"` |
| Position `@D` at a depth, `@@depth` | `depth` |
| `scan_depth`, `@@scan_depth` | Keep in `ext`. Keywords scan this round and the last, up to 20 messages (Format 7.2) |
| `probability`, unless `useProbability` is `false` | `chance` is a percentage (0–100) per round |
| `group`, `group_weight`, `group_override`, `sticky`, `cooldown` | Keep in `ext`. Entries can now activate together or repeat. Flag conflicts for the author |
| `vectorized` unless constant or marked `@@activate` | `retrievable`, with `title` from the entry's name or comment if available |
| `delay` (in messages) | Keep in `ext`. A delay of N messages has no exact equivalent in rounds |
| `@@activate_only_after N`, `@@activate_only_every N` | If N counts player turns, use a condition such as `round >= 5` or `round > 0 && round % 5 == 0` |
| `@@is_greeting N` (0 is `first_mes`) | A scenario entry with `when: "opening == 'greeting_<N+1>'"`. Preserve the character's audience with `knownBy` |
| `@@ignore_on_max_context` | `priority: 0` |
| `{{char}}`, `{{user}}` in any case, such as `{{Char}}`; `{{// …}}` | `{{char}}`, `{{player}}`, `{{// …}}`, since SillyTavern macros ignore case |
| `<char>`, `<bot>`, `<user>` in any case | `{{char}}`, `{{char}}`, `{{player}}` |
| `{{pick:…}}`, `{{random:…}}`, with `:` or `::` | Use `{{random::a::b}}` for a single choice in an opening or one per round in an entry. Split at `::` or at unescaped commas when there is no `::`. Flag changes to how long a choice lasts, especially SillyTavern's stable `pick`. Keep nested choices and those in other fields in `ext` |
| Other macros, such as `{{time}}` and `{{roll:…}}` | Escaped as `\{{…}}`, or rewritten as plain text; the source is kept in `ext` |
| Recursion, other decorators, regex scripts | Not mapped; the source is kept in `ext`. To replace recursion, add to an entry the keywords of the entries whose text mentions one of its keywords. |

## Importing SillyTavern chats

A chat's JSONL becomes a session of the card's story. Give the session its own `id`, name the `scenario` and include the story's `id`, `name` and `version` in `story` when available. Use the default seat `you` as the persona's ID in the header's `characters`.

| Source | Troupe |
| --- | --- |
| The greeting and its swipes | Separate roots. Use `from: "system"` and `opening` for a matching opening. Keep the greeting as it was shown. A reply with no matching opening is a model message |
| `is_user` lines | `from: "player"` and `char: "you"`, with the persona's `name` in the header |
| `is_system` lines | `from: "system"` and `hidden: true` |
| Other lines and swipes | `from: "model"`, with the speaking character's ID as `char`. Alternative replies are siblings |

Every root's `set` records `scene.location`, `scene.present` and `scene.players` as well as explicit starting values (Format 11.1). For a chat with Mira, the scene could start with `{"scene.location": "", "scene.present": ["you", "mira"], "scene.players": ["you"]}`.

Keep saved messages and session entries literal. When copying literal words into text that resolves macros, such as a persona description, escape each `\` as `\\` and each `{{` as `\{{` in one pass before JSON encoding. Otherwise a quoted `{{own.pin}}` could reveal a variable (Format 9).

## Exporting to Character Card V3

A story's first character exports with a lossy mapping, the import table in reverse where it can be. The original story, exactly as it was, goes under `extensions.troupe`. Flag keywords that can't keep their meaning in the target reader, such as edge stars interpreted literally.

| Troupe | Character Card V3 |
| --- | --- |
| `name`, the first alias, `description`, `examples`, `avatar` | `nickname` and `name`, or `name` alone without aliases; `description`, `mes_example`, the icon asset |
| The openings with `content` of the first scenario whose cast includes it; its `premise`, `briefing` | `first_mes` and `alternate_greetings`; `scenario`, `creator_notes` |
| The story's `authors`, `tags`, `version` | `creator`, `tags`, `character_version` |
| Its own entry with `position: "system"`, known only by it and the narrator | `system_prompt` |
| Its own entry with `depth: 0`, known only by it and the narrator | `post_history_instructions` |
| Its other entries without `when` | `character_book` entries: keys, constant, position, and `enabled: false` for `disabled`; in the entry's `extensions`, as SillyTavern reads them, `depth` with `position: 4`, `probability` and `vectorized` for `retrievable` |
| Its entries whose `when` is one of the `hit()` forms above | `character_book` entries likewise, with `secondary_keys` and `selective: true`, and the matching `selectiveLogic` in `extensions` |
