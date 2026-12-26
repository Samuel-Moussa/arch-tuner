# Arch Tuner

**Tune FPGA and ASIC flow files in your browser, with every setting explained and every change reviewed before you save it.**

[**Open Arch Tuner**](https://samuel-moussa.github.io/arch-tuner/)

Architecture files and flow configurations are long, and one value can depend on several others. Arch Tuner opens the file, lists its settings with their line numbers, and shows what the tool documentation says about them. It is a single HTML page that works offline.

## Supported files

| Flow | Input |
|---|---|
| VTR | Architecture XML |
| OpenFPGA | Architecture XML |
| Timing constraints | SDC |
| Vivado | XDC |
| Quartus | QSF |
| LibreLane / OpenLane | JSON, YAML or Tcl configuration |

The Results tab compares reports from **VPR, Vivado, Quartus and LibreLane**.

## What it does

- **Finds the settings.** Each one appears with its current value and line number.
- **Shows the rules.** Rules from the official tool documentation are shown in red.
- **Marks the risky ones.** ⚠ means the setting has a high impact on the design.
- **Shows the expected effect.** You see the direction in which a change is expected to push the result.
- **Keeps linked settings in step.** When one value depends on another, Arch Tuner updates both and shows you, for example the switch-box and connection-box patterns when a VTR wire length changes.
- **Saves exactly.** Only the characters of the values that change are rewritten. You review a before/after diff, then download the new file and a backup of the original.
- **Compares real results.** Load a baseline report and one or more new reports side by side.

## How to use it

Arch Tuner is a plain web page for modern browsers such as Firefox or Chrome, on Linux, Windows or macOS. Nothing needs to be installed.

1. Open the [web page](https://samuel-moussa.github.io/arch-tuner/), or download `index.html` and open it in a browser.
2. Load a supported file and change the values you want to test.
3. Go to **Save**, review the diff, and download the new file and the backup.
4. Run your own tool on the new file.
5. Load the old and new reports in **Results** and compare the numbers.

## Limits

- The expected effect is a **direction, not a measurement**. Arch Tuner does not run synthesis, placement, routing or timing analysis.
- Always confirm a change with your own tool runs before relying on it.

## Privacy

Your files never leave the browser. They are read and edited on your computer, and nothing is uploaded.

## About this repository

This repository holds the built page only. The readable source is not included.

## License

- **Free** for personal, educational, academic and non-commercial research use.
- **Credit required:** if Arch Tuner helped your published work, cite *Arch Tuner by Samuel Moussa*.
- **Commercial use** (by a company, or in any paid product, service, course or contract work) needs a written agreement with the author first, which may include a licence fee or a revenue share.
- Copying, modifying or redistributing the code needs written permission.

See [LICENSE](LICENSE) for the full terms. For a commercial licence, open an issue in this repository.
