# Troupe authoring brief

One page for people and for LLMs asked to write Troupe files. Give it to a model whole, with the request. It is informative; [Troupe Format](../spec/format.md) is normative, and the [authoring guide](authoring.md) has patterns for bigger stories.

**A complete story:**

```json
{
  "troupe": "0.16",
  "kind": "story",
  "characters": [{
    "id": "mira",
    "name": "Mira",
    "description": "A sarcastic starship engineer.",
    "entries": [
      { "id": "ship", "knownBy": "everyone", "keywords": ["Kestrel"], "text": "The Kestrel is Mira's patched-up freighter." },
      { "id": "debt", "text": "Mira owes the Corvane syndicate money." }
    ]
  }],
  "scenarios": [{
    "id": "kestrel",
    "openings": [{ "id": "docked", "content": [{ "speaker": "mira", "text": "*She doesn't look up.* It's supposed to sound like that." }] }]
  }]
}
```

**Shapes.** Author IDs start with a lowercase letter and use only `a–z`, `0–9` and `_`, at most 64 characters. An opening needs an `id`. Give it an array of `content` parts as above, or omit `content` to set up the scene without dialogue. `examples` is an array of exchanges, each an array of lines like `{"speaker": "char", "text": "…"}`. Example speakers can also be `player` or a character ID. Write Markdown and put actions in italics in the speaker's own part.

**Scenarios** hold `openings`, `premise`, `cast`, `entries` and `variables`. The default cast is a player seat `you` and every story character. Use `{"seat": "boss"}` for a named seat, `{"character": "kai"}` for a story character and `{"character": "kai", "player": true}` to reserve Kai for a player. A `spoiler` cast member starts offstage. An opening's `set` gives starting values, as in `{"scene.location": "vault", "state.bell": 11}`.

**Entries.** An entry with only `id` and `text` is always on for those who know it. Add `keywords` to match words in this round or the previous one, up to 20 messages (Format 7.2). Use a star at either end for partial matches, as in `vault*`. A round covers the players' turn and the replies to it. Use `when` for conditions, `chance` for a percentage per round (0–100) and `priority` for importance (0–100). Use `position: "system"` for rules, or `depth: N` to place text N messages from the end of the history.

**Secrets.** A character's entries, examples and variables are for that character and the narrator by default. Descriptions, summaries and cast notes are public once the character is revealed. World and scenario entries default to everyone. Set `knownBy` to `"everyone"` or list all the characters who know an entry. Include the owner if they know it too. The narrator always knows it. Use `["narrator"]` for the narrator alone.

**Variables** need `id`, `type` (`bool`, `int`, `string`, `character`, `enum` with `values`, or `set`) and `description`. An optional `name` labels the variable. `by` defaults to `["model"]`. Use `["player"]` for player choices and `[]` for opening-only values. Use `per: "cast"` for one value per cast member, `initialFor` for exceptions to `initial`, and `per: "*"` for a map updated as a whole.

**Names.** Scenarios and every `set` use full names such as `state.bell`, `state.trust.kai`, `characters.kai.nerve` and `worlds.veyra.tide`. A character or world reads only its own variables, as `own.nerve`. Put an entry that reads `state` in the scenario.

**Macros.** `{{char}}` names the character the text belongs to, `{{player}}` the player's character. `{{state.bell}}`, `{{own.nerve}}`, `{{state.trust[player]}}` and `{{scene.location}}` show values. A `character` variable holds an ID or `""` for no one. It shows a name unless a label overrides it. Ordinary strings stay literal. Macros work in descriptions, summaries, examples, premises, briefings, cast notes, story entry texts and openings including media `alt`. Use `{{random::rain::fog}}` only in entry text or openings. Options can include other macros except `random`. Names, titles, labels, keywords and saved messages stay literal.

**Traps**

1. Combine tests with `&&`, `||` and `!`. Use single quotes inside conditions, as in `"when": "state.phase == 'escape' && !hit('guard')"`. Look up a computed key with brackets, as in `state.trust[char]`.
2. Show values in the text that needs them. A macro in public text can reveal a secret.
3. Use IDs for speakers, cast members, `knownBy` lists and `scene.present`. Write `"speaker": "elena"` for Elena Voss.
4. Characters, seats, worlds and scenarios can't be called `char`, `player`, `narrator`, `everyone` or `session`. Reserve `you` for a seat. Author IDs can't be reserved words such as `var`, `loop`, `function` or `package`.
5. Omit empty optional fields. Never substitute `null`.

Validate the result against `https://docs.troupes.ai/schema/0.16/story.schema.json` and fix every error before returning it. Check by hand that IDs are unique, references resolve, and conditions and macros use declared variables. Check that `min` never exceeds `max` and that initial and opening values are in range.
