# Installation

## Requirements

- Paper 1.21.6 - 26.3 or Folia 1.21.11 - 26.3
- Java 21 (1.21.x) or Java 25 (26.x)
- Internet access on first start, so the server can download the Discord library (JDA)

## Steps

1. Download the jar from Modrinth or the GitHub releases page.
2. Put it in your server's `plugins/` folder.
3. Start the server.
4. Run `/fireoptimizer gui` in game.

The default settings are meant to be safe for most servers. Optional tuners are off by default.

## Updating

Replace the jar and restart. New config keys are added to `config.yml` and `messages.yml` automatically and your existing values are kept.

Older versions stored `message.yml`; it is renamed to `messages.yml` on first start. Runtime data is moved into `plugins/FireOptimizer/data/`.

## Building from source

```
mvn package
```

The jar is written to `target/`. JDA is not shaded; the server downloads it at startup through the `libraries:` entry in `plugin.yml`.