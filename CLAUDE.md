# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

kotlinJT is a Kotlin Multiplatform library that reads and writes JT files (ISO 14306). Read `README.md`
(architecture in three layers, design principles), `DESIGN.md` (the decision record) and issue #1 (the
scope) before changing anything.

## Working method

The method is the personal skills `dev-workflow` and `spec-round` (`~/.claude/skills/`); the
repository has no skills of its own. What they take from this project:

- Work queue: the issues of `haumacher/kotlinJT`, bugs first, then the open entries of
  `SPEC_COVERAGE.md` in the order of the milestones in issue #1. An entry becomes `done` only with a
  committed test tagged `// spec: Figure N` or `// spec: §x.y` and named in its Evidence column.
- Gate: `./gradlew ktlintFormat`, then `./gradlew check`. A `NoClassDefFoundError` in a test that was
  green is a stale build (concurrent Gradle runs): `--rerun-tasks`.
- Commit to `main` and push every time. `DESIGN.md` changes in the same commit as the code.
- The specifications (Siemens JT File Format Reference, v10.0 Rev-C and v9.5 Rev-D) are copyrighted:
  cite them by section or figure number, never commit them.

## Doctrines

- **Lossless by layer**: layer 0 keeps the bytes, layer 1 everything including unknown segments as
  opaque blobs, layer 2 says what it leaves out. B-rep is preserved, never interpreted.
- **Refusals speak**: what cannot be decoded gives a named load note, never silence and never an
  exception out of the API.
- **Write one version, read broadly**: JT v10 with the simplest legal encodings; the reader handles
  what real producers write.
- **Files of real producers are the proof.** A file written by this library tests only its own dialect.
  If a needed file is missing, stop and say so. The file of a bug report becomes a fixture.
- Units and up-axis are explicit in the model. `commonMain` stays free of platform APIs.

## Traps of probe tests

- Compare decoded models, not bytes (the same model may be encoded differently), and compare the whole
  document, not only its geometry: damage may show in a preserved field.
- Exact coordinates only if the codec of the file is lossless. Byte order is that of the file.
- Layer 2 does not show opaque segments; that is no defect.
- The vertex count declared by a shape node counts the vertices used by its primitives, not the
  distinct records.
- `assertTrue(ok, message)` computes the message even on success: use the lambda form.
