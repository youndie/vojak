---
id: B-18
title: "What the first kaputt run left alive in the core and the kore bridge"
status: open
priority: P3
size: S
stage: stage-3-adoption
---

# B-18 — What no test pins: the first kaputt run

Mutation testing reaches vojak through sborka's `sborka.mutation` convention: kaputt, with its version pinned by sborka (youndie/kaputt#5). `vojak-core`, `vojak-postgres`, `vojak-jdbc` and `vojak-kore` apply it.

## How it was run

No `fix:` commit has touched module code, so there was nothing to replay. The first run instead mutates `vojak-core` and `vojak-kore` from the repository's first commit, on the JVM. `vojak-postgres` and `vojak-jdbc` were left out: their suites need a database (`vojak-jdbc` starts one in Docker).

```bash
LOCAL=1 ./gradlew --no-configuration-cache :vojak-core:mutationTest \
  -Pmutation.since=$(git rev-list --max-parents=0 HEAD) -Pmutation.targets=jvm
```

| module | mutants | killed | timed out | survived | never executed | time |
|---|---|---|---|---|---|---|
| `vojak-core` | 114 | 59 | 1 | 54 | 18 | 167 s |
| `vojak-kore` | 4 | 2 | 0 | 2 | 0 | 7 s |

## Holes

1. **`ElectionTiming`'s invariants are tested by nothing** (`ElectionTiming.kt:19–27`).
   - Each of the three `require` calls can be removed, and its `<` turned into `<=`.
   - Its defaults can be moved by one: a 15 s server lease, a local lease of half of it, renewal every third, a poll every 2 s.

   These are the numbers the election's safety argument rests on: a local lease shorter than the server's, and renewal before the local lease runs out. A timing that breaks them is accepted today without a word.
2. **`Backoff`'s validation and the waits' defaults** (`Vojak.kt:157–169`).
   - The `require` can be removed. `initial = 0` is accepted when `isPositive` turns into `>= 0`.
   - The defaults can be moved by one: 50 ms initial, 1 s max, and `withLock`'s `DEFAULT_WAIT` of 30 s.
3. **The wait for the previous leader stops on one condition only** (`Election.kt:145`). `!left.isPositive() || lost.isCompleted` can become `&&`. So no test sees the wait end because the local lease ran out, nor because the lease was lost while waiting, as opposed to both at once.

## Not holes

- **Message text**: `Exceptions.kt`, `LockName.kt:70`, `Vojak.kt:130`, `ElectionTiming.kt:25–27`, and both kore survivors (`ElectionParticipant.kt:19`). The meaning of these failures is carried by their exception type, not by the wording.
- **`LockName.toString` and `Namespace.toString`** (`LockName.kt:16`, `:32`), together with the label `requireName` is given (`LockName.kt:20`, `:36`). They are read by people. The advisory key is derived from `value`, not from `toString`.
- **`?: campaign.cancel()` after a timed-out `cancelAndJoin`** (`Election.kt:66`, negated null check). `cancelAndJoin` cancels before it starts waiting, so on the timeout path the campaign is already cancelled and the second `cancel()` changes nothing.
