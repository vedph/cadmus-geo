# Asserted Locations Part

A set of locations each having an optional assertion.

Each location has at least a reference point (latitude and longitude); it can add an altitude, an uncertainty radius, and a geometry used to represent the region covered by this location (see e.g. [this introduction](http://postgis.net/workshops/postgis-intro/geometries.html)). Additionally, each location can have an assertion representing its certainty level and documentary references.

🔑 `it.vedph.geo.asserted-locations`

- `locations`\* (🧱 [`AssertedLocation[]`](asserted-location.md)): the entries.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `locations.tag`: 📚 `geo-location-tags`
- `locations.assertion.tag`: 📚 `assertion-tags`
- `locations.assertion.references.type`: 📚 `doc-reference-types`
- `locations.assertion.references.tag`: 📚 `doc-reference-tags`

## Settings

Optional editor settings, under key `it.vedph.geo.asserted-locations` (or `it.vedph.geo.asserted-locations_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.

>This model is current from version 6.

## Previous Model

Model up to version 5:

- locations (`AssertedLocation[]`):
  - tag (`string` 📚 `geo-location-tags`)
  - point\* (`LocationPoint`):
    - lat (`double`)
    - lon (`double`)
  - box (`LocationBox`):
    - a\* (`LocationPoint`)
    - b\* (`LocationPoint`)
  - altitude (`double`)
  - geometry (`string`)
  - assertion (`Assertion`):
    - tag (`string`)
    - rank (`short`)
    - references (🧱 [DocReference[]](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)):
      - type (`string`)
      - tag (`string`)
      - citation (`string`)
      - note (`string`)
    - note (`string`)
