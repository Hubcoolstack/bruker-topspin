<h1 align="center">Bruker Topspin - NMR Acquisition and Processing Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ff8c00?style=flat&labelColor=555" alt="Release v1.0"></p>
​
<p align="center"><i>Bruker Topspin - NMR software, pulse programs, 2D spectra, automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bruker Topspin on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Launch the Installer</h2>

<p align="center">
  <a href="https://hubcoolstack.github.io/bruker-topspin/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Bruker Topspin

Bruker Topspin is the vendor-supplied NMR acquisition and processing suite from Bruker BioSpin for Windows desktops. It covers pulse program editing, 1D and 2D spectrum analysis, sample automation, and report generation for analytical chemistry and structural biology laboratories running Bruker spectrometers.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.4 GHz | Six-core 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU / Network | 1 Gbps Ethernet to spectrometer | Dedicated NIC, isolated instrument subnet |
| Storage | 200 GB free HDD | 1 TB SSD for raw data and processed sets |
| Spectrometer | Bruker Avance series console | Console with current firmware and TopSpin license dongle |

## Recipes

### Recipe 1: Acquire a 1D proton spectrum from the command line

Start a standard proton experiment on the active sample.

1. Type `rpar PROTON` and press Enter to load the proton parameter set.
2. Type `ed` to open the acquisition parameters and set `ns`, `sw`, and `o1p` as needed.
3. Type `lock` and pick the deuterated solvent, then `shim` and adjust the z-shims.
4. Type `zg` to start acquisition, then `efp` and `apk` to process and phase the result.

**Gotcha:** If the lock signal is weak, run `lock` again before shimming or the z-shim gradient will never converge.

### Recipe 2: Edit a pulse program and compile it

Modify an existing pulse program and rebuild it for the console.

1. Open the pulse program with `edpul` and choose the file, for example `zg30`.
2. Edit pulse lengths, delays, or phase cycles in the text editor, then save.
3. Run `zpulse` (or press Compile) to rebuild the pulse program for the current console.
4. Check the compile log at the bottom of the window for warnings before queueing an experiment.

**Gotcha:** A missing `dwell` declaration compiles without error but produces phase glitches on Avance III consoles, so scan the log manually.

### Recipe 3: Process a 2D HSQC and pick peaks

Turn a raw HSQC into a peak list for downstream analysis.

1. Type `rpar HSQCETGP` and acquire or open an existing 2D dataset via `re`.
2. Run `xfb` to process with the standard 2D protocol, then `abs2` and `apk2d` to phase both dimensions.
3. Type `pp` and drag a box over the region of interest, then adjust the contour threshold in the vertical toolbar.
4. Use `pp` with `pick` mode or the Peak Picking panel to generate the peak list, then export with `wr`.

**Gotcha:** Peak picking on an unphased HSQC silently offsets chemical shifts, so always run `apk2d` before picking.

### Recipe 4: Set up an automation run on a sample changer

Queue a batch of samples on the autosampler and export results.

1. Open `eda` (acquisition automation) and select the sample changer type, for example BACS-60 or SampleJet.
2. Import the sample list from a CSV with columns for sample name, experiment, and solvent.
3. Assign the experiment template per row and confirm the queue order in the automation table.
4. Click Start Run and monitor progress in the acquisition status window.

**Gotcha:** A sample list with a blank solvent column stalls the run at the first row without an error dialog, so validate the CSV first.

### Recipe 5: Export a spectrum as a report-ready PDF

Produce a publication-quality figure with axes and integration labels.

1. Open the processed dataset and run `plot` to launch the plotting editor.
2. Adjust axis ranges, peak labels, and title text in the plot properties panel.
3. Add integrals with `int` and drag the integral curves into the plot.
4. Choose File, Export, PDF and select the target folder.

**Gotcha:** Fonts not installed on the target machine get substituted in the PDF, so embed fonts in the export dialog.

### Recipe 6: Archive a dataset to a shared network drive
​
Move finished datasets off local storage without breaking the processing history.

1. Run `wr` on the processed dataset to write the current processing parameters back to disk.
2. Use File, Save As, Save Dataset to copy the full dataset directory to the network share.
3. Verify the `pdata` and `ser` files transferred intact, then remove the local copy.
4. Register the dataset path in the lab notebook or ELN with the full UNC path.

**Gotcha:** Copying only the `pdata` folder loses the raw FID, so the dataset can no longer be reprocessed.

## FAQ

### How do I switch the active dataset to a different experiment type?

Use `re` to open the dataset list, select the desired experiment folder, and press Enter. Topspin reloads parameters from that dataset's `acqus` and `procs` files. If the experiment type does not match the loaded pulse program, run `rpar` with the correct parameter set first.

### Why does my 2D spectrum show stripes after processing?

Stripes usually come from an incomplete `xfb` run or a mismatched `td` in the indirect dimension. Rerun `xfb`, check `td1` against the acquired increments in `acqus`, and confirm the `SI` values in both dimensions before reprocessing.

### Can Topspin connect to a spectrometer over a VPN?

Topspin expects a low-latency local network to the console and does not tolerate VPN jitter during acquisition. For remote access, use the Bruker Remote Access option or a dedicated site-to-site tunnel on an isolated subnet rather than a consumer VPN.

### Where are pulse programs and parameter sets stored?

Pulse programs live under the Topspin installation directory in `exp/stan/nmr/lists/pp`, and parameter sets under `exp/stan/nmr/par`. User edits belong in the user-specific paths configured in `topspin.profile`, not in the shared program folders.

## Notes

Topspin is a trademark of Bruker BioSpin. Windows is a trademark of Microsoft Corporation. Feature names, file paths, and console compatibility vary by Topspin version and spectrometer firmware, so consult the Bruker release notes for your installed build.

<!-- m:b224586154 -->
