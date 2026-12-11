# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.4] - 2026-11-10

### Fixed

- `jolt.yaml` and `jolt.yaml.ffi` exclude the core names they redefine
  (`load` and `read`) in their ns forms, as the JVM convention is. Clojure
  warns about the clash on every load, and jolt is about to (jolt#1576).

## [0.0.3] - 2026-11-09

### Fixed

- Map pairs whose key or value is `false` or null are kept. `a: false` and
  `q: ~` used to vanish.
- An empty plain scalar reads as nil, where clj-yaml gives nil and this
  library gave "".
- Only plain scalars are type-resolved, with the `True`, `FALSE` and `Null`
  case variants. Quoted scalars stay strings, so `'true'` and `'42'` no longer
  come back as a boolean and a number.
- `load-all` no longer stops at a null document.
- `dump` lays out block YAML the way SnakeYAML does and ends with a newline.
  It no longer writes trailing spaces after keys, puts a nested map's sequence
  at column 0, single-quotes strings with line breaks, or leaves `~`
  unquoted.

### Changed

- `clj-yaml.core/generate-string` accepts trailing options.

## [0.0.2] - 2026-09-06

### Fixed

- `jolt.yaml` loads on jolt versions that report an unresolved symbol in a
  nested body. The mutually recursive readers and writers are declared, and
  JVM Clojure needed the same.
- A mapping that skipped a key or value carried a garbage parse context from
  then on, losing its anchors and options. It now carries the context of the
  value read.
- The SnakeYAML event reader destroys its parser and buffer on exit, including
  on an exception.

## [0.0.1] - 2026-07-09

### Added

- `jolt.yaml` `load`, `load-all` and `dump` over libyaml's event parser. `load`
  infers booleans, integers, floats and null from scalars, and keywords are
  opt-in with `{:keywords true}`.
- clj-yaml compatibility: `parse-string` and `generate-string`, with
  `:keywords true` as the default.
- The `org.snakeyaml.engine.v2` event surface (the Event hierarchy,
  `LoadSettings`, `Parse` and the ten event types with marks, anchors and
  tags), for libraries such as yamlscript's parser that dispatch on SnakeYAML
  classes.
