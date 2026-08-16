# Runtime and retrieval hardening

Use this reference when a persistent package has a script, bridge, save adapter, World Info index, or any other place where state authority and prompt retrieval can drift apart.

## One mutable owner

Choose exactly one mutable runtime authority, normally a versioned runtime module plus its canonical snapshot and append-only event log. World Info, cards, HTML markers, summaries, and dashboards are projections or fallbacks; they must not become a second state owner.

Every consequential mutation follows this order:

`validate legality -> resolve deterministically -> append committed event -> apply delta -> serialize projections`

Do not use language-runtime `assert` statements as a legal-action boundary. A disabled assertion mode must never allow an illegal mutation. Reject invalid actions with an explicit domain error before changing state.

## Commit events so they can be replayed

Use canonical JSON (stable key ordering, stable separators, UTF-8) before hashing. An event should retain, as applicable:

- event ID and sequence index;
- mechanic and ruleset version;
- actor and target stable IDs;
- input payload and resolved delta or result;
- prior and result state hashes;
- previous event hash and this event hash.

Seed any randomness from stable committed coordinates. A replay starts at the frozen initial state and re-applies events; it is not a comparison against an already-mutated snapshot. Test exact replay and save/reload equivalence after both ordinary and failed actions.

## Preserve fact provenance at field granularity

Facts with external, disputed, or time-sensitive authority need more than a source list. Store provenance next to the value:

`value, authority, source_id, verified_at, confidence, expires_at, activation_status`

Keep a source registry with source type, scope, retrieval time, and allowed use. A current external reference may supply a current lookup, but it must not silently rewrite a committed historical event. Bind formal events to their own ruleset or patch version.

## Treat retrieval keys as executable rules

World Info keys and retrieval patterns are a routing layer, not harmless labels. Classify each key before release:

- **Class A:** distinctive native-language or otherwise unambiguous phrases;
- **Class B:** short identifiers, guarded by case-sensitive boundary-aware matching;
- **Class C:** ordinary words or handles, allowed only with a person, organization, or scene-context guard;
- **Class D:** generic mechanics, registered individually with explicit contextual activation.

Do not use aggregate entity labels as broad triggers when individual records are available. Split identity, roster/role, relationship, and mechanism entries so one message cannot pull an entire archive. Keep mutable facts out of static lore entries.

## Lint retrieval before packaging

Build a retrieval audit with positive, negative, and mutation cases. It should show that an intended phrase retrieves the right entry; an ambiguous phrase does not; and removing a guard causes the test suite to fail. Add token-budget scenarios for short chat, direct mention, a crowded meeting, and a mechanism-heavy turn. Inspect assembled context for duplicate identity data and accidental public/private leakage.

Maintain explicit viewer allowlists for each projection. Unknown viewers receive the least-privileged public view. Test both that allowed fields are present and forbidden fields are absent.
