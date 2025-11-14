# FLIM-CPU User Guide

This single-page manual summarizes the FLIM-CPU project background, installation paths, primary workflows, and the algorithms that are already implemented in the current codebase.

## Project Background

Fluorescence Lifetime Imaging Microscopy (FLIM) resolves micro-environments by measuring how long fluorophores remain in the excited state before returning to the ground state. Commercial FLIM workstations often ship with closed-source or GPU-only software, which limits transparency and extensibility. FLIM-CPU provides a fully CPU-based, open-source toolchain so that researchers can reproduce lifetime analysis, batch processing, and visualization on commodity hardware while keeping fine-grained control of the algorithms.

The project originated from multichannel time-correlated single-photon counting (TCSPC) experiments and focuses on:

- Reproducing the core instrument features while exposing the fitting/processing interfaces for customization.
- Leaning on the Python ecosystem (NumPy, SciPy, lmfit, Matplotlib, PyQt) for a cross-platform workflow that is straightforward to maintain.
- Streamlining large-scale offline analysis via ROI management, batch queues, and visualization helpers.

## Software Overview

- **Runtime options**:
 Download the packaged executable from [GitHub Releases](https://github.com/JulyP4/FLIM-CPU/releases) and run it directly (recommended for most users).
- **Distribution**: Release builds bundle Python and dependencies.

## Quick Tour (pair with screenshots)

### 1. Launching the application

<div align=center>
<img src="./img/Open the executable file to start the program.png" alt="Launch executable">
</div>

Open `FLIManalyse_CPU_dir.exe` (terminal-enabled build) to start the program. A console shows the runtime log (left) while the interactive panel appears on the right.

### 2. ROI Selection Panel

<div align=center>
<img src="./img/ROI Selection Panel.png" alt="ROI selection panel">
</div>

1. Two independent panels handle **ROI Selection** and **FLIM Processing**. Either panel can be used on its own. The **Options** menu lets you toggle Dark Mode.
2. Use **Pan** to drag images with the left mouse button. Switch to **ROI selection** to draw new ROIs.
3. Supported inputs include ImageJ-style multidimensional TIFF files (OME-TIFF, HyperStack) as long as they contain spatial dimensions (Y, X) and optional T/Z/C axes. ImageJ files automatically flatten C/T/Z into `(F, H, W)` time stacks; generic TIFFs assume the first dimension is the frame axis.
4. The canvas displays the active frame. Scroll to zoom, use Pan to move, and use ROI selection to draw ROIs. Green rectangles denote saved ROIs; the red rectangle is the ROI currently being edited. Adjust its position, size, and angle, or click outside to cancel.
5. You can rotate the active (red) ROI, zoom in/out, or clear all ROIs via the buttons on the right.
6. **Create Template** stores the dimensions/angle of the active ROI. Select a template from the list (darker entries are active) and click the image to instantiate it; adjust as needed. Templates can be deleted or deselected with the corresponding buttons.
7. Every confirmed ROI appears in the ROI list with its coordinates/size. The last column contains a **Delete (<font color=red>×</font>)** button, which only activates when that ROI is selected (red frame). Selecting an ROI turns it red for edits; canceling restores the previous state.
8. Use the edit panel to fine-tune the active ROI. **Confirm** saves it, while **Cancel** discards the edit.
9. **Export ROI data** writes the ROI metadata for all images to CSV. **Export ROI TIF files** saves cropped ROI images from the current view into a folder. The export buttons activate only when the ROI list is non-empty and no ROI is being edited (all frames are green).

### 3. ROI Selection Result Export

<div align=center>
<img src="./img/ROI Selection results export.png" alt="ROI export">
</div>

Use the tabs at the bottom to switch between imported images. ROI templates are shared globally, while each image maintains its own ROI list. **Export ROI data** aggregates all ROI metadata across images; **Export ROI TIF files** exports all ROIs for the currently selected image (each ROI receives the `_roiXXX` suffix, as illustrated on the right).

When exporting ROI TIF files, a prompt asks whether you want to choose the destination manually. Click **Yes** to select a folder or **No** to save to the default location (a folder named after the image is created beside the source file).

### 4. FLIM Processing Panel

<div align=center>
<img src="./img/FLIM processing Panel.png" alt="FLIM processing panel">
</div>

1. TIFF upload rules mirror those of the ROI panel. When you add a folder, every target file inside (including subfolders) is queued.
2. Tail-fitting strategies:
   - **Custom** (fixed index): Specify the starting frame relative to the peak intensity and fit the decay tail from that point (default: 1 frame past the peak).
   - **Fraction** (relative window): Automatically starts the fit at a given fraction (for example, 80%) of the decay curve after the peak.
   - **Auto** (adaptive tail-window grid search, default): Scans tail start times from 0.5–2.5 ns in 0.25 ns steps and intensity thresholds from 0.20–0.60 in 0.10 steps, evaluates each combination with `_select_tail_data`, and picks the most stable tail. For overall or ROI fitting the method allows the background to vary within ±3 σ_tail, limits IRLS to 8 iterations, and uses a 1e-4 convergence tolerance. Pixel-level fitting defaults to a fixed 1.0 ns start and a 0.30 intensity threshold for speed, but automatically falls back to the “80% after peak” split when fewer than `min_tail_points` (default 5) remain. This adaptive strategy is the most robust choice under noise or background bias.
3. **Fitting settings** include the excitation **Frequency** (e.g., 40 MHz), the number of exponential **Components** (1 component is the most stable default), and an optional **Median Filter** for spatial smoothing (typically disabled to preserve pixel detail).
4. Use **Clear list** to remove all uploaded TIFF files.
5. The file table displays the overall lifetime estimated from each image’s decay after applying the intensity threshold. Changing the minimum intensity threshold updates these lifetimes, and clicking a value opens the detailed view.
6. The **Jet** panel controls the colormap min/max lifetimes (default min 0, max equals the global max lifetime). The **Intensity** panel defines the minimum and maximum intensity thresholds (default min 0, max equals the global max intensity). Pixels below the minimum are excluded from the global fit and shown as black; those above the maximum saturate at 100. These settings also define the outputs saved via **Save All**.

### 5. Processing Progress

<div align=center>
<img src="./img/Processing progress.png" alt="Processing progress">
</div>

A modal dialog tracks batch progress. The current implementation processes roughly a 1,000-pixel image in ~5 seconds on a typical CPU.

### 6. Fitting Details Panel

<div align=center>
<img src="./img/Fitting details Panel.png" alt="Fitting details">
</div>

Clicking any lifetime value in the file list opens the Fitting Details panel, which includes three tabs: the overall decay fit (**Fitting Curve**), the lifetime map and histogram (**Lifetime Matrix**), and textual diagnostics (**Parameter Details**).

- Two horizontal bars beneath the UI define the intensity thresholds. Pixels below the minimum are excluded from the global fit and rendered black; pixels above the maximum saturate at 100 with linear scaling in between.
- The lifetime histogram includes its own Jet color bar to specify the endpoints of the colormap.
- Each view can be saved individually. After tuning the thresholds, click **Save global parameters and close** to persist the Jet/Intensity ranges and sync them back to the FLIM processing panel.

<div align=center>
<img src="./img/Jet and Intensity.png" alt="Jet and Intensity">
</div>

### 7. Exporting FLIM Results

<div align=center>
<img src="./img/FLIM processing results export 1.png" alt="Result export 1">
</div>

<div align=center>
<img src="./img/FLIM processing results export 2.png" alt="Result export 2">
</div>

**Save All** writes every processed TIFF’s outputs using the active Jet and Intensity settings. A folder named after each TIFF is created next to the source file, containing:

- Pseudocolor lifetime images.
- Parameter logs (TXT).
- Raw lifetime/error matrices (CSV).

## Algorithm Fundamentals and Code Mapping

### 1. Signal model

The current implementation emphasizes **tail fitting**: after the decay peak, a subset of samples is fit with an \(n\)-component exponential model

<div align=center>
<img src="./img/model.png" alt="model">
</div>

- `FLIMAnalyzer._select_tail_data` determines the default starting index (~80% past the peak) and applies user overrides for time gates or thresholds.
- The constant background term `C` is estimated from the tail median and either fixed or slightly relaxed inside `_fit_pixel`.

### 2. Tail-window strategies

`FLIMAnalyzer._select_tail_data` underpins every tail-fit mode exposed through **Analyse → Tail Fit**. The GUI options map to the following logic:

- **Auto (default)**: Adaptive grid search scanning tail start times (0.5–2.5 ns in 0.25 ns steps) and normalized intensity thresholds (0.20–0.60 in 0.10 steps). Each combination is tested and ranked by residual robustness.
  - The winning window allows the background to drift within ±3 σ_tail and caps IRLS iterations at 8 with a 1e-4 tolerance to keep the solution stable even with noise or background bias.
  - Pixel-level fits default to a fixed 1.0 ns start and a 0.30 threshold for speed, and fall back to the “80% after peak” split when fewer than `min_tail_points` (default 5) survive.
  - This is the recommended strategy unless a specific experiment requires manual gating.
- **Fraction**: Uses `fraction_start_index` to start fitting at a fixed fraction after the peak—useful when lifetimes are known to cluster in the tail.
- **Custom**: Honors `custom_start_index`, allowing manual gating relative to the peak.

GUI controls map to code parameters as follows:

| Code parameter | GUI control | Purpose |
| --- | --- | --- |
| `use_tail_fit` | Tail Fit toggle | Enables the `_select_tail_data` pipeline |
| `tail_method` | Tail method dropdown (Auto/Fraction/SNR/Custom) | Selects the strategy |
| `tgate_ns`, `frac_below_peak` | Advanced sliders | Adjust the default time gate and amplitude cutoff |
| `fraction_start_index`, `custom_start_index` | Numeric inputs | Provide explicit values for fraction/custom modes |

### 3. Parameter initialization

- `_estimate_initial_parameters` (global fit) and `_fit_pixel` (per-pixel fit) use log-linear regression to seed lifetimes and evenly distribute total intensity across components.
- The initial values depend on `n_components`. The GUI currently exposes 1–3 components; one component remains the validated default.

### 4. Fitting strategy

- `scipy.optimize.least_squares` solves the weighted nonlinear least-squares problem, modeling Poisson noise to de-emphasize low-count pixels.
- After fitting, diagnostics such as AICc and reduced chi-square (`redchi`) feed into the “Result Detail” dialog.

### 5. Smoothing and robustness

- An optional 3×3 median filter (`_apply_median_filter`) suppresses isolated hot pixels. It is disabled by default.
- Iteratively reweighted least squares (IRLS) parameters—including `c_band_k` and `irls_max_iters`—remain configurable to tune robustness.

### 6. IRF deconvolution (not yet enabled)

- `_flim_model` contains hooks for instrument response function (IRF) convolution, and `load_irf_data` can ingest IRF traces.
- The current UI does not expose IRF imports, so production workflows rely purely on tail fitting without IRF deconvolution or offset corrections. Future releases will document the IRF path once activated.

## FAQ

- **The GUI will not launch**: Ensure PyQt5 and other GUI dependencies are installed and that you have an active display server.
- **Fits do not converge**: Reduce the number of exponential components, tweak the tail window, or temporarily disable the median filter to inspect raw noise.
- **Results look biased**: Verify that background subtraction is consistent and that batch jobs reuse identical settings across files.

## Contributing and Support

- Report issues (with logs) via the GitHub Issues page when you run into bugs.
- Pull requests for code or documentation improvements are welcome; please open an Issue first to discuss major feature ideas.
- Maintainer contact: `ruoyu.jiang@ntu.edu.sg`.
