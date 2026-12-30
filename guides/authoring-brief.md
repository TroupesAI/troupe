# Troupe authoring brief

One page for people and for LLMs asked to write Troupe files. Give it to a model whole, with the request. It is informative; [Troupe Format](../spec/format.md) is normative, and the [authoring guide](authoring.md) has patterns for bigger stories.

**A complete story:**

```json
{
  "troupe": "0.15",
  "kind": "story",
  "characters": [{
    "id": "mira",
    "name": "Mira",
    "description": "A sarcastic starship engineer.",
    "entries": [
      { "id": "ship", "keywords": ["Kestrel"], "text": "The Kestrel is Mira's patched-up freighter." },
      { "id": "debt", "knownBy": ["mira"], "text": "Mira owes the Corvane syndicate money." }
    ]
  }],
  "scenarios": [{
    "id": "kestrel",
    "openings": [{ "id": "docked", "content": [{ "speaker": "mira", "text": "*She doesn't look up.* It's supposed to sound like that." }] }]
  }]
}
```

**Shapes.** IDs start with a lowercase letter and use only `a–z`, `0–9` and `_`, at most 64 characters. Openings belong to scenarios and are `{"id", "content"}`, or `{"id"}`, with an optional `name`, for one the model writes; `content` is an array of parts, `[{"speaker": "mira", "text": "…"}]`, never a string. `examples` is an array of exchanges, each an array of `{"speaker": "char" | "player" | id, "text"}`. Write text in Markdown, not HTML, and put a character's actions in italics in the speaker's own part.

**Macros.** `{{char}}` is the character the text belongs to and `{{player}}` the player's character. `{{state.bell}}` and `{{own.nerve}}` show values: a value with a label shows its label, and a character or location ID shows its name. `{{scene.location}}` and `{{scene.present}}` show where the scene is and who is there, and `{{pick::a::b}}` picks one option at random. Macros work in descriptions, summaries, examples, premises, briefings, notes, entry texts, openings and image `alt`. Every other field, such as a name, title, label or keyword, is used as written, and so are conditions and what players and models write.

**Entries:** `{"id", "text"}` is always on. Add `keywords` to activate on words, `position: "system"` for rules, or `depth: N` to place the text N messages from the end of the history instead; `knownBy: ["id"]` for secrets or one character's instructions, `when` for conditions, `chance` (a percent, 0–100), `priority` (0–100, higher is more important). `sticky` and `cooldown` count rounds, as `round` in conditions does: one player message and the replies to it.

**Scenarios** hold `openings` and, for larger stories, `cast` (an object without `character` is a player seat; the default is one seat and every character), `premise`, `entries` and `variables`. An opening's `set` gives starting values: `{"scene.location": "vault", "state.bell": 11}`.

**Variables** need `id`, `type` (`bool`, `int`, `string`, `enum` with `values`, or `set`) and `description`. Numeric state uses integers, so use a scale such as 0–100. An optional `name` labels the variable. `by` defaults to `["model"]`. Use `["player"]` for player choices and `[]` for opening-only values. Use `per: "cast"` for one value per character. Read a scenario's variable as `state.bell`, a character's own as `own.nerve`, another character's as `state.kai.nerve`, and one key as `state.trust.kai`.

**Traps:**

1. Everyone knows a character's entries unless `knownBy` is set. Put secrets in `knownBy` entries.
2. CEL uses `&&`, `||` and `!`, never `and`, `or` or `not`. Use single quotes in CEL to avoid escaping the quotation marks in JSON, as in `"when": "state.phase == 'escape' && !hit('guard')"`. Look up a computed key with brackets: `state.trust[char]`.
3. State keys in `set` are written as they are read: `"state.bell"`, `"state.kai.nerve"`, never `"bell"` or `"own.nerve"`.
4. Don't count on a value reaching the model by itself: show it in the text that needs it, such as an entry with `{{state.bell}}`.
5. `speaker`, `knownBy`, cast `character` and `players` take character IDs, not names: `"speaker": "elena"`, not `"Elena Voss"`.
6. `knownBy: ["narrator"]` is for the narrator alone; in `characters` mode, an explicit `knownBy` hides an entry from the narrator unless it lists `narrator`. Put narrator-only clues in the scenario so they still apply when a character leaves.
7. Characters, worlds and scenarios can't be called `char`, `player`, `narrator`, `session`, `state`, `scene`, `players` or `own`, a variable can't be called `scene` or `own`, and no variable key can be `char` or `player`; no ID can be a CEL word such as `var`, `loop`, `function` or `package`.
8. Leave the player's character out unless the story defines it; then mark its cast member `player`.
9. Don't write `null`, and don't write `""` or `[]` for a field without a value: leave it out.

Validate the result against `https://docs.troupes.ai/schema/0.15/story.schema.json` and fix every error before returning it. Check by hand that IDs are unique, references resolve, and conditions and macros use declared variables. Check that `min` never exceeds `max` and that initial and opening values are in range.
