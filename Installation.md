Requires Pathfinder: Wrath of the Righteous and [Unity Mod Manager](https://www.nexusmods.com/site/mods/21). [Kineticist Elements Expanded](https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/344) is optional.

1. Download `KineticExpansions-<version>.zip` from the [latest release](https://github.com/mintyfresh/KineticExpansions/releases/latest).
2. In Unity Mod Manager's **Mods** tab, drop the zip onto the window or use **Install Mod**.

Kinetic Expansions works alongside Kineticist Elements Expanded, DarkCodex and Kinetic Duelist.

## Building from source

The build uses [mise](https://mise.jdx.dev) and a bash shell, and expects the game's Linux Steam install (run through Proton). Set `WrathPath` in `mise.toml` if your game is installed elsewhere.

```sh
mise install       # one-time toolchain setup
mise run build     # build the mod
mise run test      # run the unit tests
mise run deploy    # build and copy into the game's Mods folder
```

`deploy` needs Unity Mod Manager installed in the game first.

The full design, including every level, burn cost and rules clarification, is in [docs/Archetypes.md](https://github.com/mintyfresh/KineticExpansions/blob/main/docs/Archetypes.md) and [docs/Blasts.md](https://github.com/mintyfresh/KineticExpansions/blob/main/docs/Blasts.md).

