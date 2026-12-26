# Geo Location

A single geographic location, defined by a point (latitude and longitude, and optionally an altitude) with a label, plus optionally an uncertainty radius, a geometric representation, and a note.

- `eid` (`string`): an optional entity ID for this location.
- `label` (`string`): the label of the location, e.g. "Rome".
- `latitude` (`double`): the latitude coordinate, expressed in degrees. Valid latitude values range from -90.0 (south pole) to 90.0 (north pole).
- `longitude` (`double`): the longitude coordinate, expressed in degrees. Valid longitude values range from -180.0 (west) to 180.0 (east).
- `altitude` (`double`): the optional altitude, in meters above sea level.
- `radius` (`double`): the uncertainty radius in meters. This represents the radius of a circle whose center is the point defined by the latitude and longitude, and within which the actual location is likely to be found. The value is omitted if the point is considered exact.
- `geometry` (`string`): the geometric representation of the object, usually in WKT or GeoJSON.
- `note` (`string`): a generic note.
