# Amber Singularity

**A black hole visual mod for Starsector** · v1.0 · by Trevari31

[**Download AmberSingularity_v1.0.zip**](https://raw.githubusercontent.com/Trevari31/AmberSingularity/main/AmberSingularity_v1.0.zip) · [Changelog](./CHANGELOG.txt) · [Installation](#installation) · [Settings](#settings)

![A black hole with a thin white-hot rim, an amber spiral disk and concentric rings of dust against a dark starfield](./preview.png)

*Simulated preview using the v1.0 artwork. The layout of the outer rings varies by system.*

Amber Singularity replaces the purple glow around standard black holes with a rotating amber accretion disk. The bright inner rim gives way to copper spiral arms and warm dust, ice and asteroid rings. The center stays black.

Look for the amber rim inside black hole jump points in hyperspace. The jump point itself stays purple. Map icons keep their familiar silhouettes in orange.

| At a glance | Details |
|---|---|
| Starsector | 0.98.5a-RC10 |
| Required mods | None |
| Existing campaigns | Adding and removing the mod mid-save were both tested in-game |
| Gameplay | Gravity, hazards, orbits and campaign balance stay the same |

## Installation

**TriOS** — Install the [mod ZIP](https://raw.githubusercontent.com/Trevari31/AmberSingularity/main/AmberSingularity_v1.0.zip) in TriOS. The amber spiral icon identifies the mod. TriOS can check for updates, display the changelog and download the current version using standard Version Checker metadata. TriOS is optional.

**Manual install**

1. Close Starsector and the launcher. Download [AmberSingularity_v1.0.zip](https://raw.githubusercontent.com/Trevari31/AmberSingularity/main/AmberSingularity_v1.0.zip).
2. Extract the archive and place the **AmberSingularity** folder in **Starsector/mods**.
3. Check that the file path is `Starsector/mods/AmberSingularity/mod_info.json`.
4. Enable **Amber Singularity** in the launcher and load your campaign.

To remove the mod, use **Save Copy** to keep a backup, exit the game and disable Amber Singularity in the launcher. Reload the campaign and check that the usual visuals have returned.

## Settings

Close the game before editing `AmberSingularity/data/config/settings.json`. Restart the game to apply changes. Find the key ending in the suffix below and change only its value.

| Key suffix | Default | Effect |
|---|---|---|
| `Halo` | `true` | Adds a moving highlight around the horizon. Turn it off to keep the spiral disk alone. |
| `RingFilter` | `true` | Tints the outer rings. If you see unusual colors with another graphics mod, try turning this off. Some purple may return. |
| `JumpLight` | `true` | Brightens the miniature black hole seen inside jump points. |
| `ReverseFlow` | `false` | Reverses disk rotation when enabled. |

## Compatibility and feedback

The mod targets the standard `black_hole` type. Custom black holes may keep their own artwork. Overhauls that also change black holes, rings or lighting can affect the result.

If something looks off, open a GitHub issue with your Starsector version, a screenshot, your other visual mods and where you saw it (in-system, in hyperspace or on the map).

## Credits

Created and tested by **Trevari31**. The mod uses recolored Starsector icons and ring textures. AI tools assisted with the code and artwork, including the spiral disk. Starsector is by Fractal Softworks.

<details>
<summary>Verify the v1.0 download</summary>

SHA-256 of <code>AmberSingularity_v1.0.zip</code>

```text
8adf687c3779f994844195e07fd324157050590b7f8e49255aa389c1c9396811
```

</details>
