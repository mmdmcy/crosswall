# crosswall

A command-line generator for wallpapers that show a Latin cross on a black background, with dim colors for screens that stay on for long periods.

It needs Python 3.10 or newer and the Pillow package. It writes PNG files and sends nothing over the network.


## Layout

- `src/crosswall/cli.py`: The `crosswall` command: `generate` and `list-presets`.
- `src/crosswall/generator.py`: The cross geometry, the luminance check and the pixel-shift offsets.
- `src/crosswall/presets.py`: The laptop and desktop resolutions.
- `tests/test_generator.py`: Tests for the geometry, the styles, the presets and the command line.
- `examples/`: Three sample PNG files, one per style.
- `pyproject.toml`: The package metadata and the dependencies.


## Status

| Check                                          | Linux | macOS | Windows |
|------------------------------------------------|-------|-------|---------|
| `pytest` (24 tests)                            | Y     | N     | N       |
| `crosswall generate` writes PNG files          | Y     | N     | N       |
| `crosswall generate --style bright` on OLED is refused | Y | N | N     |
| `ruff check`                                   | N     | N     | N       |

N: not run there. Checks ran on Linux with Python 3 and Pillow in a scratch virtual environment.


## Use

```sh
crosswall generate --preset 1920x1080
crosswall generate --preset 1920x1080 --style night
crosswall generate --preset 3840x2160 --panel led --style bright
crosswall generate --width 3440 --height 1440 --shift 8
crosswall generate --all --out wallpapers
crosswall list-presets
```

Without `--out`, the files go to `./output`. A name looks like `crosswall_1920x1080_oled_safe.png`. With `--shift N` above 1, each variant gets a `_shiftK` suffix, from `_shift0` on.

| Option | Default | Does |
|--------|---------|------|
| `--width`, `--height` | `1920`, `1080` | Sets the resolution in pixels. |
| `--preset NAME` | none | Uses a named resolution from `list-presets`. |
| `--all` | off | Writes every preset resolution. |
| `--panel oled\|led` | `oled` | `oled` applies the luminance guard; `led` does not. |
| `--style NAME` | `safe` | Picks the cross color. See the table below. |
| `--shift N` | `1` | Writes N variants, the cross moved a few pixels around a ring. |
| `--out DIR` | `output` | Sets the output folder. |
| `--force` | off | Allows a style above the OLED limit. |

Install with `pip install .` to get the `crosswall` command. Without installing, run `PYTHONPATH=src python -m crosswall ...` from the repository root.


## Styles

| Style | Color | Luminance | Allowed on OLED |
|-------|-------|-----------|-----------------|
| `safe` | `#171717` | 0.86% | Yes |
| `classic` | `#2E2E2E` | 2.73% | Yes |
| `night` | `#442E10` | 3.22% | Yes |
| `amber` | `#B3781E` | 23.11% | No |
| `bright` | `#FFFFFF` | 100% | No |

On `--panel oled`, `crosswall generate` stops with an error for a style above 5% luminance. `--force` writes it anyway. The luminance is the relative luminance of the sRGB color.


## Resolution presets

| Device | Names |
|--------|-------|
| `laptop` | 1366x768, 1536x864, 1920x1080, 1920x1200, 2240x1400, 2560x1440, 2560x1600, 2880x1800, 3024x1964, 3456x2234 |
| `desktop` | 1920x1080, 2560x1440, 3440x1440, 3840x2160, 5120x1440, 7680x2160 |


## Build

Nothing is compiled. The package needs `Pillow>=10.0`, which pip installs with the package. The tests need `pytest>=8.0`, from the `dev` extra:

```sh
pip install ".[dev]"
python -m pytest
```


## License

MIT, see `pyproject.toml`.
