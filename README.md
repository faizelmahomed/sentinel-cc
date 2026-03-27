# sentinel-cc

Claude Code plugin — instant codebase context, reliable execution, structured workflows.

## What it does

Sentinel makes Claude Code more reliable without slowing it down or restricting native tools. It's built in layers — each one works independently, each adds value on top of the last.

## Layers

### Layer 1: Context — available now

Uses [codeinsight](https://github.com/faizelmahomed/codeinsight) to give Claude instant project understanding at session start. One tree-sitter AST analysis pass, delivered in under 200ms.

### Layer 2: Reliability — coming soon

Git and task enforcement via stop hooks. Claude can't abandon uncommitted work or unfinished tasks.

### Layer 3: Execution — coming soon

Managed code execution via `exec:<lang>` routing with background tasks and output capture.

### Layer 4: Structure — coming soon

Adaptive orchestrator skill — planning, mutable discipline, verification for complex tasks.

## Dependencies

- [codeinsight](https://github.com/faizelmahomed/codeinsight) — fast codebase analyzer (Rust binary)

## License

MIT
