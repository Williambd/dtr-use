# dtr-use — Agent Skill for DTR

An [Agent Skills](https://agentskills.io/specification) skill that teaches coding agents how to build, navigate, execute, preview, and debug R data analysis pipelines with [DTR](https://github.com/Williambd/DTR).

## What is DTR?

DTR is a Rust CLI that organizes R data analysis as a directed acyclic graph of nodes. Each node holds a single tidyverse expression chained via R's native `|>` pipe. It supports four node types — input, process, chart, and model — plus merge nodes for joining branches.

## Note on agent skill from the DTR README:

An important part of DTR is the agent skill. While I think dtr is a great tool in general, I recognize that adding each node via shell isn't the most intuitive for humans. This can probably be fixed via an excellent gui that uses the CLI, but that's just not the thing I'm personally most interested in building right now. The dtr-use skill repo is my attempt to build the optimal interface for doing analysis in dtr (I'm using pi-mono, but trying to keep it broadly compatible). (Side note: the economics of building a skill interface for a new tool are really strange. The cost of learning to use a new tool is basically being transfered from the user to the creator, which is a wierd tradeoff to experience.)

The agent skill is basically being developed by experimentation: over the next few months I'm going to be trying various data analysis projects, and when I get behaviour that I think is suboptimal for DTR, I add patterns and antipatterns. One reason this is seperate from the DTR project itself is that I think it's possible people will find other interfaces or even agent patterns they want from DTR, and I want to divide the ecosystem into chunks that are as atomic as possible.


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
