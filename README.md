# Joeverhood

A BepInEx mod for Everhood 2 that adds a weapon swap key, overworld sprint, and a shorter God Machine bomb screen.

## What it does

- **Weapon swap.** Press one key to switch back to the weapon you held before. The game keeps one weapon slot, so this restores the previous choice.
- **Overworld sprint.** Hold one key to move faster outside battle.
- **God Machine bombs.** Shorten how long God Machine's bombs cover the screen. The on-screen indicator stays the same length, so the timing hint still works.

Each change has its own on/off switch. You can turn one off and keep the others.

The mod also stops the game from sending a run to the leaderboards while any of the three changes is on. Score upload, achievements, high scores and star counts are all blocked during that run. This keeps a modified run out of the official rankings. Turn every change off to send scores again.

## Install

1. Install [BepInEx 5.4](https://github.com/BepInEx/BepInEx/releases) into the Everhood 2 folder.
2. Download the latest release.
3. Copy `Joeverhood.dll` and `ILUtils.dll` into `BepInEx/plugins/`. The mod needs both files.
4. Start the game once. BepInEx writes the config file on the first start.

## Use

Open `BepInEx/config/com.github.decibillyjoel.joeverhood.cfg`, or use a config editor. Each section holds one change.

### Swap Weapon

| Setting | Default | Meaning |
| --- | --- | --- |
| `Disable Swap Weapon Modification` | `false` | Turn the swap key off |
| `Swap Weapon Button` | `LeftShift` | Key that swaps back to the previous weapon |

### Overworld Shmovement

| Setting | Default | Meaning |
| --- | --- | --- |
| `Disable Overworld Shmovement Modification` | `false` | Turn overworld sprint off |
| `Sprint Button` | `LeftShift` | Key that sprints |

The two default keys are the same. Change one of them when both changes are on.

### God Machine

| Setting | Default | Meaning |
| --- | --- | --- |
| `Disable God Machine Modification` | `false` | Turn the bomb change off |
| `God Machine Bomb Screen Time Scalar` | `0.25` | Share of the original time the bombs stay on screen, from `0` to `1` |

A value of `0.25` means the bombs cover the screen for a quarter of the usual time. A value of `1` keeps the original time.

The game reads the config at startup. A change in the file needs a game restart. A change made in an in-game config editor applies on its own.

## Uninstall

1. Delete `Joeverhood.dll` from `BepInEx/plugins/`.
2. Delete `BepInEx/config/com.github.decibillyjoel.joeverhood.cfg` to remove the settings.

Leave `ILUtils.dll` in place when another mod needs it.

## Build

```sh
dotnet restore --locked-mode
dotnet build
```

The project targets `netstandard2.1` and needs BepInEx 5.4. It reads the game assemblies from a local Everhood 2 install and `ILUtils.dll` from `libs/ILUtils/`. The version is `0.0.2`. A pushed tag builds the release through GitHub Actions.

## License

MIT. See [`LICENSE.md`](LICENSE.md).
