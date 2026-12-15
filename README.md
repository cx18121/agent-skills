# Agent Skills

My personal agent skill library

## Install with Pi

Clone the repository:

```bash
git clone https://github.com/cx18121/agent-skills.git
```

Add the absolute `skills` directory to Pi's `skills` setting:

```json
{
  "skills": ["/absolute/path/to/agent-skills/skills"]
}
```

Restart Pi. You can also link every skill in this repository into `~/.agents/skills` and verify the setup:

```bash
./scripts/bootstrap
./scripts/check
```

`scripts/bootstrap` creates symlinks in `~/.agents/skills` without overwriting unmanaged third-party skill directories. `scripts/check` verifies every repository skill link.

## Licenses

Original work in this repository is available under the MIT License. Several skills include work from other projects under their own licenses. See [THIRD_PARTY.md](THIRD_PARTY.md) and the license files inside those skill directories.
