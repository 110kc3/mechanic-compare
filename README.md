# Mechanic Compare

Find game movement implementations that fit your game engine, with code references and integration boundaries.

> Compare parkour and first-person movement implementations across Godot, Unity, Garry's Mod, Rust, and Minecraft.

## Compare the implementations

<!-- comparison:start -->
| Implementation | Source context | Reviewed mechanics | Integration shape | Declared terms | Runtime check |
| --- | --- | --- | --- | --- | --- |
| [Faith Runner](comparisons/parkour.md#faith-runner) | engine-independent / Rust | wall-run, vault, slide, ledge-grab | subsystem | Unknown | not-run |
| [Beatrun Community Edition](comparisons/parkour.md#beatrun) | garrys-mod / Lua | wall-run, vault, wall-climb | gamemode | WTFPL | not-run |
| [NOSHOT First Person Controller](comparisons/parkour.md#noshot) | godot / C# | wall-run, wall-climb, vault | controller-project | MIT | not-run |
| [Park’s Edge](comparisons/parkour.md#parks-edge) | minecraft / Java | wall-run, wall-climb, vault, slide | mod | CC0-1.0, MIT (conflicting) | not-run |
| [Still Alive / Mirror’s Edge Unity port](comparisons/parkour.md#still-alive) | unity / C# | wall-run, vault | game-port | Unknown | not-run |
| [Dani simple FPS movement](comparisons/parkour.md#dani-fps) | unity / C# | jump, slide | movement-baseline | MIT | not-run |
<!-- comparison:end -->

Read the [full comparison and source entry points](comparisons/parkour.md) or query [data/implementations.json](data/implementations.json).

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/catalog.py query --engine godot --mechanic wall-run --json
python scripts/catalog.py check
```

## Documentation

- [Agent Guide](docs/agent-guide.md)
- [Methodology](docs/methodology.md)
- [Validation Plan](docs/traction.md)
- [Worklist](NEXT.md)
