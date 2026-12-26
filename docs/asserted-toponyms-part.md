# Asserted Toponyms Part

A set of toponyms each having an optional assertion. Each toponym is a composite proper name, with an optional entity ID and assertion.

🔑 `it.vedph.geo.asserted-toponyms`

- `toponyms`\* (🧱 [`AssertedToponym[]`](asserted-toponym.md)): the toponyms.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `toponyms.tag`: 📚 `geo-toponym-tags`
- `toponyms.name.language`: 📚 `geo-name-languages`
- `toponyms.name.tag`: 📚 `geo-name-tags`
- `toponyms.name.pieces.type`: 📚 `geo-name-piece-types`
- `toponyms.name.assertion.tag`: 📚 `assertion-tags`
- `toponyms.name.assertion.references.type`: 📚 `doc-reference-types`
- `toponyms.name.assertion.references.tag`: 📚 `doc-reference-tags`

## Settings

Optional editor settings, under key `it.vedph.geo.asserted-toponyms` (or `it.vedph.geo.asserted-toponyms_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
