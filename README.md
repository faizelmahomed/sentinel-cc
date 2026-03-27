# sentinel-cc

Claude Code plugin — instant codebase context, reliable execution, structured workflows.

## What it does

Sentinel makes Claude Code more reliable without slowing it down or restricting native tools.

## Layers

### Layer 1: Context (codeinsight) — available now

Gives Claude instant project understanding at session start. One tree-sitter AST analysis pass, delivered in under 200ms.

**What Claude learns in one shot:**
- Tech stack and frameworks (Next.js, Go/Gin, React, Stripe, etc.)
- Data models and schema locations
- Key code locations (handlers, components, services, middleware)
- API routes and integration points
- Git activity (branch, recent commits, hot files)
- Developer notes (TODO/FIXME/HACK)
- Security signals (eval usage, hardcoded secrets, SQL injection)
- Test coverage map
- Dead code and architectural issues
- Tooling (CI, linting, testing frameworks)

**Performance:**

| Codebase size | Time |
|---|---|
| 14 files | 60ms |
| 500 files | 180ms |
| 800 files | 750ms |

### Layer 2: Reliability — coming soon

Git and task enforcement — Claude can't abandon uncommitted work or unfinished tasks.

### Layer 3: Execution — coming soon

Managed code execution via `exec:<lang>` routing with background tasks and output capture.

### Layer 4: Structure — coming soon

Adaptive orchestrator skill — planning, mutable discipline, verification for complex tasks.

## Building

Requires Rust toolchain.

```bash
cargo build --release
```

## Usage

```bash
codeinsight /path/to/your/project
```

## Supported languages

JavaScript, TypeScript, TSX, Python, Rust, Go, C, C++, Java, Ruby, JSON

## License

MIT
