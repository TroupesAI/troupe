# Troupe conformance protocol

The conformance suite for the Troupe spec is a set of language-neutral JSON cases in `cases/`. Any implementation can run it by reading each case, setting up its inputs, performing each test's operation, and comparing the result with `expect`. Libraries live in their own repositories and run it as part of their tests.

This document is the contract between the cases and a runner. When a case and this document disagree, report it as a bug in the suite.

## 1. Case files

Cases live in `cases/<area>/<topic>.json`, one folder per area of the spec:

| Area | Covers |
| --- | --- |
| `state` | Recorded state and keyed variables (Format 8) |
| `macros` | Macro parsing and rendering (Format 9) |
| `cel` | Conditions (Format 10) |
| `activation` | Entry activation and order (Format 7, 11.3) |
| `knowledge` | Who knows a part or a character (Format 7.4, 11.5) |
| `roots` | Roots made from openings (Format 6.3, 11.1) |
| `sessions` | Session lines, players and the cast (Format 11) |
| `checks` | Checks and unknown fields (Format 13, 15.3) |
| `parsing` | Raw files (Format 2.2, 11, 12, 13, 14, 15.2, 15.3) |
| `examples` | The spec's worked examples |

The order of cases doesn't matter. A case file is one JSON object, described by [`case.schema.json`](case.schema.json), which `bun run check` applies:

| Field | Type | Meaning |
| --- | --- | --- |
| `description` | string | What the case covers, with spec sections. Informative. |
| `note` | string | Optional. How an expected value was derived, such as a time interval. Informative. |
| `story` | object | The story, as a JSON document. |
| `storyFile` | string | Instead of `story`: a path to a story JSON file, relative to the case file. A `story.json` is a package's (Format 12.3), and a `sessionFile` beside it in `sessions/` is one of that package's sessions. |
| `session` | object | Optional. `{"header": SessionHeader, "messages": [Message, …]}`. `messages` lists the session's lines after the header, in file order (Format 11). |
| `sessionFile` | string | Instead of `session`: a path to a `.jsonl` session file, relative to the case file. |
| `tests` | array | The tests (section 3). |

`storyFile` and `sessionFile` may point into the repository's `examples/` folder, outside `conformance/`, so a library that copies the suite copies `examples/` with it, under its [CC BY 4.0](https://github.com/TroupesAI/troupe/blob/main/spec/LICENSE) license.

Stories and session headers given as objects leave out `troupe`: before anything else, `check` validation included, the runner sets it to the spec version. If no story is given, the story is `{"troupe": <the spec version>, "kind": "story"}`. Cases that test raw input instead use `parse` tests (section 3.6), which take their input inline.

## 2. Setup for each test

Every test starts from a fresh copy of the case's inputs. Tests don't affect each other.

- **Levels.** A story reader (Format 15.2) skips cases with a session, `root` tests and `parse` tests of `kind: "session"` or marked `"level": "session"`.
- **Conforming inputs.** Every case with tests other than `check` and `parse` has a `check` test expecting no codes. It confirms that the inputs conform (Format 15.1).
- **The scenario** is the one the session names, or the first in the story without a session. A missing scenario follows Format 11.6.
- **`at`** names the message at which to read state, knowledge and the environment (Format 10.1). Omit it for the session's head, which defaults to its last message line. With no messages use the starting state with no players.
- **`for`** names the character a message is being written for, or `narrator`. Where an input names an owner by ID, cases use an unambiguous ID.

## 3. Tests

Each test has `type`, an optional `name` and `note` (informative), the inputs below, and `expect`. Results are compared this way:

- **Equality** is deep JSON equality. Object key order is ignored, array order matters, and numbers compare as IEEE 754 doubles.
- **Subset** comparisons check only the keys `expect` lists; other keys in the actual result are ignored.
- Lists are compared in the order the spec defines, such as cast order.

### 3.1 `state`: state at a message (Format 8.6)

| Input | Meaning |
| --- | --- |
| `at` | Evaluation point (section 2). |
| `absent` | Optional. State keys that must not be present. |

Compare `expect` as a subset of the state flattened by state key (Format 8.5). Include `scene.location`, `scene.present`, `scene.players` and every variable in use. A `"cast"` variable has one key per cast member, such as `state.trust.kai`. A `"*"` variable has one key holding the whole map.

### 3.2 `macro` (Format 9)

| Input | Meaning |
| --- | --- |
| `text` | Entry text. |
| `owner` | A character, world or scenario ID, or `session` for literal text. Defaults to the scenario. |
| `notes` | Instead of `owner`, a character or seat ID whose cast notes contain `text`. |
| `at` | Evaluation point (section 2). |
| `for` | Recipient (section 2). Omit when no message is being written. |
| `part` | Instead of the fields above, `{message, index}` selects the text of a saved part. |

`expect` is the resulting string.

### 3.3 `cel` (Format 10)

| Input | Meaning |
| --- | --- |
| `expr` | An entry condition. |
| `at` | Evaluation point (section 2). |
| `char` | The recipient's ID, default `""` for the narrator. A character's own condition reads its owner as `char`. |
| `self` | The owner's ID, or `session`. Defaults to the scenario. |

`hit()` scans for the recipient (Format 7.2). If `expect` is a boolean, the expression must type-check and evaluate to it. A runtime error counts as `false`. If `expect` is `{"checkError": true}`, the expression is a `CEL_ERROR` (Format 10.2).

### 3.4 `check`: checks (Format 15.3)

Check the story and each session independently (Format 15.3).

- `expect.codes` is the sorted list of distinct diagnostic codes reported. It is compared exactly.
- Each session line after the header is validated against `message.schema.json`. Validators assert `format`, so a malformed timestamp is `SCHEMA`.
- `SCHEMA` covers schema failures, such as `null`, `""` or `[]` in most optional fields (Format 2.2).
- `check` tests don't use `UNREADABLE` or `UNSUPPORTED_VERSION`; `parse` tests (section 3.6) cover them.
- `expect.includes` lists `{code, at}` pairs that must each appear, compared on both fields.

Locations:

| Location | Form | Example |
| --- | --- | --- |
| In the story | A JSON Pointer, with array indices | `/scenarios/0/entries/1/when` |
| In a session header | `header/<pointer>` | `header/characters/0/id` |
| In a message (its schema failures included) | `message:<id>/<pointer within the message>` | `message:3/set/state.hp` |

The header itself is at `header`, and a message itself at `message:<id>`.

A diagnostic points to the value at issue. In particular,

- A reference points to the string making it, a location cycle to each `parent` in it and a contradictory bound to `min`.
- A state key is one pointer segment as written (`/set/scene.present`). An invalid map value points to its key, an invalid set member to its index.
- A schema failure points to the instance location of the failing keyword. A missing property or forbidden combination points to the object, a forbidden property to itself and a duplicate list item to the list. For an `anyOf` with no matching branch use the deepest failure.
- A duplicate ID points to each later `id`. Check characters, worlds, scenarios and then seats in scenario order, with seats pointing to `seat`. Check the header separately. Locations follow world order. Within a scenario a repeated character, seat or world points to its later `character`, `seat` or list item.

### 3.5 `knows` (Format 7.4, 11.5)

| Input | Meaning |
| --- | --- |
| `message`, `part` | A message ID and the zero-based index of a part. |
| `character` | Instead of a part, the ID of a character. |
| `field` | For `character`, one of `profile` (default), `examples` or `variables`. |
| `at` | Evaluation point for `character` (section 2). |

`expect` lists who knows it in code point order. Include the character IDs and `narrator` when applicable. For `"everyone"` follow Format 7.4.

### 3.6 `parse`: raw input (Format 2.2, 11, 12, 13, 14, 15.2, 15.3)

| Input | Meaning |
| --- | --- |
| `kind` | What the input is: `story` (a `.troupe.json` file), `session` (a `.troupe-session.jsonl` file) or `package` (a `.troupe` ZIP archive). |
| `text` | The input as a string, encoded as UTF-8 to get its bytes. |
| `base64` | Instead of `text`: the input's bytes, in base64. Used for bytes that aren't valid UTF-8 text and for binary formats. |
| `level` | Optional. `"session"` when `expect` depends on a package's sessions, which a story reader may leave unread (Format 15.2). |

The runner parses the bytes, a session only up to its header when that names another version, though its size counts all its bytes, checks the version and, unless the input is `UNREADABLE` or `UNSUPPORTED_VERSION` (Format 15.3), validates against the schema, with unknown properties as `UNKNOWN_FIELD` (Format 13). For a package it checks the archive and its `story.json` and, for a session reader, every session in it including agreement of explicit story IDs (Format 12.3, 15.2). It runs no other checks; `check` tests cover them.

`expect.codes` is the sorted list of distinct codes reported, compared exactly. A conforming input has none.

### 3.7 `active` (Format 7, 11.3)

| Input | Meaning |
| --- | --- |
| `at` | Evaluation point (section 2). |
| `for` | Recipient (section 2), default `narrator`. |
| `retrieved` | References of entries the app finds relevant, none by default. |

`expect` lists active entry references (Format 2.4). List character, world and scenario entries together in code point order, then session entries in order of last addition. This comparison tests replacement order without prescribing placement across owners. These tests use only deterministic probabilities.

### 3.8 `root` (Format 6.3, 8.6, 11.1)

| Input | Meaning |
| --- | --- |
| `opening` | ID of the opening to play. Omit for a start without an opening. |
| `players` | IDs of the characters people play, in order. |
| `set` | Optional starting values chosen by the players. |

Use the case's scenario and any header definitions to start a new path. Compare `expect` with the root's complete `set` and any opening `content`, before adding any other text or changes. A pick in these tests has identical options.

## 4. Numbers and text

- Compare numbers as doubles after parsing, so `8` and `8.0` are equal (Format 2.2).
- Compare strings code point by code point after JSON unescaping, without normalization.

## 5. Adding cases

- Put a case in the folder for its area, named after its topic: `state/open-maps.json`.
- Prefer small inline stories.
- Test failed checks in separate cases, with `check` and `parse` tests; other tests need conforming inputs (section 2).
- Keep inputs to what the tests read.
- When an expectation depends on ambiguous spec text, fix the spec text.
- Cite current sections in `description`, as `Format 7.2`.
