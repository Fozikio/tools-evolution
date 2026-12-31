# @fozikio/tools-evolution

> **This repository is archived.** These tools have been part of [cortex-engine](https://github.com/Fozikio/cortex-engine) since 1.0.0, and that project is a retired experiment too. Nothing here is maintained.


> **Built into cortex-engine v1.0.0+**
> These tools are now included in [`@fozikio/cortex-engine`](https://github.com/Fozikio/cortex-engine) core — no separate install needed. This package remains available for use with cortex-engine **v0.x only**. If you're on v1.0.0+, just install `@fozikio/cortex-engine`.


Evolution tracking plugin for cortex-engine. Propose and track identity changes -- shifts in values, preferences, patterns, or beliefs -- with an auditable proposal workflow.

## Install

```
npm install @fozikio/tools-evolution
```

## Tools

| Tool | Description |
|------|-------------|
| `evolve` | Propose an identity evolution with change description, trigger, confidence level, and dimension |
| `evolution_list` | List evolution proposals filtered by status (proposed, applied, rejected, reverted) |

## Usage

List the package under `plugins` in your cortex config (`.fozikio/agent.yaml`, or `.fozikio/config.yaml` if you have no `agent.yaml`). The engine imports it and registers its tools:

```yaml
cortex:
  store: sqlite
  plugins:
    - "@fozikio/tools-evolution"
```

## Documentation

- **[Wiki](https://github.com/Fozikio/cortex-engine/wiki)** â€” Guides, architecture, and full tool reference
- **[Plugin Authoring](https://github.com/Fozikio/cortex-engine/wiki/Plugin-Authoring)** â€” Build your own plugins
- **[Contributing](https://github.com/Fozikio/.github/blob/main/CONTRIBUTING.md)** â€” How to contribute

## License

MIT
