# Contributing to focus-engine

Thanks for your interest. The project is at an early stage (v0) and most working documents are in Korean.
Issues and pull requests are welcome in English or Korean.

## Before you start

- `docs/focus/spec-v0.2.0.md` is the frozen design baseline. Do not edit it. Design changes are recorded as `v0.2.x` entries in `CHANGELOG.md`.
- If the spec and the code disagree, or the spec is ambiguous, open an issue before implementing. Do not fill gaps in the spec with code.
- For anything larger than a small fix, open an issue first so the scope is agreed.

## Rules

**Data boundary**

- No code that sends video, image frames or raw landmarks to files, logs, crash reports or the network.
- No array-typed raw data and no bitmap fields in models, DTOs or log records.
- No `INTERNET` permission and no network dependency.
- Debug dumps are enabled by a build flag only and are not compiled into release builds.
- Do not commit recordings or captures from measurement sessions. Media files are allowed only under `docs/assets/`.

**Time**

- Durations, windows and state transitions are computed on monotonic time.
- A value derived from a frame uses the frame's capture timestamp, not the time the callback arrived.

**Module boundaries**

- Pure logic lives in `core/focus-core` only: no Android API, no `java.*` imports, deterministic behaviour.

## Development

Enable the repository hooks once per clone. The pre-commit hook checks the media file rule.

```sh
git config core.hooksPath tools/hooks
```

Build and test commands are in [README.md](README.md#build-and-test). Module details are in
`core/focus-core/README.md` and `android/focus-engine/README.md`.

## Commits and pull requests

- Mention the related ground-truth scenario (`T1` to `T11`) or research note (`RN-###`) in the commit message when there is one.
- Keep a pull request to one topic.
- CI must pass: unit tests, the merged-manifest permission check, the frozen-spec hash check and the media guard.
- Contributions are accepted under the Apache License 2.0, the license of this repository (see [LICENSE](LICENSE)).
