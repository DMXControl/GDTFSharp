# Changelog

## 0.1.1 – unreleased

- Fixed: the rotation of `Matrix` values (`Geometry.Position`) was read and written the wrong way round. GDTF writes the
  axes u, v, w of a geometry as the first three values of the first three rows and the offset as their fourth value; the
  axes are now kept as rows of the `Matrix4x4` instead of being transposed. Geometries turned around Z by +15° were read
  as −15° and vice versa (visible in fixtures with turned lenses or cells); the offset was read correctly before.

## 0.1.0

First release: the complete GDTF 1.2 format (DIN SPEC 15800:2022).

- Read and write `.gdtf` archives and `description.xml`; resources (thumbnails, wheel media, models) are kept.
- Typed model of every section: attribute definitions, wheels, physical descriptions, models, geometries (all 18
  types), DMX modes, revisions, presets and protocols. References are resolved to objects and written back as paths.
- Lenient reader with diagnostics (severity, location, line) and a strict mode; unknown content is kept verbatim.
- GDTF 1.0 and 1.1 files are read and upgraded; output is always GDTF 1.2.
- DMX helpers: computed DMX ranges, channel instances across geometry references, DMX footprints, DMX value conversion.
- Validation of fixtures against the spec (`GdtfValidator`, `GdtfArchive.Validate()`).
