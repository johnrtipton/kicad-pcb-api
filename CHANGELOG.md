# Changelog

## [0.1.2] - 2024-12-09

### Fixed

- **`add_track()` now accepts both Net objects and integers** (#1)
  - Previously, `route_connection()` passed an integer `pad.net` to `add_track()`,
    which incorrectly assumed it was receiving a Net object and called `.number` on it
  - Now handles: `None`, `Net` objects (extracts `.number`), or raw integers

- **`add_via()` now accepts both Net objects and integers** (#2)
  - Previously, passing a Net object would cause `TypeError: unhashable type: 'Net'`
    when the vias collection tried to index by net
  - Now extracts `.number` from Net objects before storing

### Changed

- Updated type hints in `add_track()` and `add_via()` signatures to reflect
  that `net` parameter accepts either `int` or `Net` object

## [0.1.1] - Original release

- Initial version from circuit-synth
