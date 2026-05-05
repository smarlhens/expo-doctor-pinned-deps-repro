# expo-doctor false positive on pinned react-navigation versions

Minimal repro for https://github.com/expo/expo/issues/45377

## Setup

```sh
pnpm install
pnpx expo-doctor
```

## Expected

17/17 checks pass. The pinned versions of `@react-navigation/bottom-tabs` (`7.15.11`) and `@react-navigation/native` (`7.2.2`) both satisfy the semver ranges declared by `expo-router@6.0.23` (`^7.4.0` and `^7.1.8` respectively).

## Actual

`expo-doctor` flags both packages as "Minor version mismatches":

```text
✖ Check that packages match versions required by installed Expo SDK
⚠️ Minor version mismatches
package                        expected  found
@react-navigation/bottom-tabs  ^7.4.0    7.15.11
@react-navigation/native       ^7.1.8    7.2.2
```

## Notes

- `pnpm exec expo install --check --json` (using bundled `@expo/cli@54.0.24`) returns `upToDate: false` and lists the two packages.
- `pnpx @expo/cli@latest install --check --json` (`55.0.x`) returns `upToDate: true`.
- Bug appears to live in `expo-router/build/doctor/index.js`, which `@expo/cli` invokes after its own `semver.satisfies` check. The same code was removed from `main` in [`baab772e`](https://github.com/expo/expo/commit/baab772e) ([PR #43461](https://github.com/expo/expo/pull/43461)) with the note "This was never entirely accurate".
- SDK 55+ is unaffected because `expo-router` no longer ships `doctor.js` and `@expo/cli` falls into the catch block.

## Environment

- expo 54.0.34
- expo-router 6.0.23
- `@expo/cli` 54.0.24 (bundled)
- node 22.22.1
- pnpm 10.33.0
