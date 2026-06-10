# homebrew-praetor

Homebrew tap for [Praetor](https://github.com/sid-valecha/praetor) — a local-first task queue and DAG executor for coding agents.

## Install

```bash
brew tap sid-valecha/praetor
brew install praetor
```

Or in a `Brewfile`:

```ruby
tap "sid-valecha/praetor"
brew "praetor"
```

## Alternatives

If you already use `pipx` you can install Praetor without this tap:

```bash
pipx install praetor-cli
```

See the [main Praetor repo](https://github.com/sid-valecha/praetor) for documentation, design notes, and source.

## Reporting issues with the Formula

If `brew install praetor` fails, please open an issue on this tap repo. For bugs in Praetor itself (CLI behavior, etc.), open an issue on the [main repo](https://github.com/sid-valecha/praetor/issues).
