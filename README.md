# dtr-use — Agent Skill for DTR

An [Agent Skills](https://agentskills.io/specification) skill that teaches coding agents how to build, navigate, execute, preview, and debug R data analysis pipelines with [DTR](https://github.com/Williambd/DTR).

## What is DTR?

DTR is a Rust CLI that organizes R data analysis as a directed acyclic graph of nodes. Each node holds a single tidyverse expression chained via R's native `|>` pipe. It supports four node types — input, process, chart, and model — plus merge nodes for joining branches.

## Installing DTR

```bash
git clone git@github.com:Williambd/DTR.git
cd DTR
cargo build --release
cp target/release/dtr ~/.local/bin/   # or anywhere on PATH
```

Make sure `~/.local/bin` (or your chosen directory) is on your `PATH`.

## Using the Skill

This skill follows the [Agent Skills standard](https://agentskills.io/specification) and works with any compatible agent, including:

- **pi** — `pi install git:github.com/Williambd/dtr-use`
- **Claude Code** — clone to `~/.claude/skills/`
- **Codex** — clone to `~/.codex/skills/`

You can also clone the repo manually and point your agent's skills directory at it:

```bash
git clone https://github.com/Williambd/dtr-use.git
```

## What the Skill Covers

- DTR installation and project initialization (`dtr init`)
- Adding nodes: input, process, chart, model, merge
- Navigation: `dtr goto`, markers, parent/child traversal
- Inspection: `dtr map`, `dtr compose`, `dtr read`, `dtr preview`
- Execution and caching: `dtr run`, `dtr cache`, `dtr clear-cache`
- Editing: `dtr write`, `dtr delete`
- Package management: `dtr add-lib`
- Best-practice patterns for atomic nodes, shared ancestors, and tidyverse idioms
- Anti-patterns to avoid (monolithic nodes, logic duplication, non-tidyverse code)

## License

MIT
