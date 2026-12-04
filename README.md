# Game Rounds

![Lady Amherst's pheasant male](vendor/game_rounds/assets/logo.png)

Advance a fixed-length round counter through scoring, disputes and finalization.

Interactive software, games and device clients · framework · 0.1.3

Framework bird: Lady Amherst's pheasant male.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-game-rounds](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-game-rounds.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-game-rounds)

## Drive the workflow

Start with `game_rounds_start()`. For each event call `game_rounds_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `game_rounds_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `game_rounds_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | rounds | x>0 | playing | start_round | x |
| playing | score | always | review | confirm_score | r |
| review | challenge | always | playing | replay_round | r |
| review | accept | r>1 | playing | next_round | r-1 |
| review | accept | r=1 | done | close_series | 0 |

Phase IDs in order from zero: idle, playing, review, done.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- rounds 2 score 0 challenge 0 score 0 accept 0 score 0 accept 0
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo game_rounds@0.1.2
blyxc native-run game_rounds-demo/main.blyx
```

Install with `nest add game_rounds@0.1.2` and import `vendor::game_rounds::game_rounds`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/game_rounds/verify_install.blyx
```

On success it prints `game_rounds: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 16 checks from your own Blyx test program, import `vendor::game_rounds::verification` and call `game_rounds_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `game_rounds_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::game_rounds::batch`. Pass the current state, an event list and a parallel numeric vector to `game_rounds_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `game_rounds_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/game_rounds/batch_example.blyx` from an extracted Nest package. It accepts the `rounds` event, stops at an unknown event and resumes from the checkpoint through `accept`. The final command is `close_series`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::game_rounds::window`. Start with `game_rounds_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `game_rounds_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 7 events twice and ends at offset 7 both times.
