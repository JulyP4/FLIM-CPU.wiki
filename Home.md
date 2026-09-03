# FLIManalyse User Guide

This single-page manual summarizes the FLIManalyse project background, installation paths, primary workflows, and the algorithms that are already implemented in the current codebase.

## Project Background

Fluorescence Lifetime Imaging Microscopy (FLIM) resolves micro-environments by measuring how long fluorophores remain in the excited state before returning to the ground state. Commercial FLIM workstations often ship with closed-source or GPU-only software, which limits transparency and extensibility. FLIManalyse provides a fully open-source toolchain so that researchers can reproduce lifetime analysis, batch processing, and visualization on commodity hardware while keeping fine-grained control of the algorithms. Every algorithm runs on ordinary CPUs out of the box; an optional GPU backend (see [Compute Backend: CPU / GPU](#4-compute-backend-cpu--gpu)) can additionally accelerate the two pixel-by-pixel fitting workflows on machines with a CUDA-capable NVIDIA GPU, without changing how the CPU path behaves.

The project originated from multichannel time-correlated single-photon counting (TCSPC) experiments and focuses on:

- Reproducing the core instrument features while exposing the fitting/processing interfaces for customization.
- Leaning on the Python ecosystem (NumPy, SciPy, lmfit, Matplotlib, PyQt, and optionally PyTorch for GPU acceleration) for a cross-platform workflow that is straightforward to maintain.
- Streamlining large-scale offline analysis via ROI management, batch queues, and visualization helpers.

## Software Overview

- **Runtime options**:
 Download the packaged executable from [GitHub Releases](https://github.com/JulyP4/FLIManalyse-release/releases) and run it directly (recommended for most users).
- **Distribution**: Release builds bundle Python and dependencies. A build with GPU support additionally bundles the CUDA/cuDNN runtime (several GB); GPU acceleration only works if that runtime is present in the build you downloaded — see [Compute Backend: CPU / GPU](#4-compute-backend-cpu--gpu).

## Quick Tour (pair with screenshots)

### 1. Launching the application

<div align=center>
<img src="./img/Open the executable file to start the program.png" alt="Launch executable">
</div>

Open `FLIManalyse_FIT.exe` (terminal-enabled build) to start the program. A console shows the runtime log (left) while the interactive panel appears on the right. The main window title is **FLIM Suite** and hosts two top-level tabs: **ROI Selection** and **FLIM processing**.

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

### 4. Compute Backend: CPU / GPU

A **Compute:** dropdown sits in the top toolbar of the FLIM processing panel, next to **Load File** / **Load Folder**. It selects the backend used for the expensive step in **Tail Fit** and **Reconvolution**: fitting every pixel of the image individually.

- **CPU** (default) — the original, always-available path. Per-pixel fits are distributed across CPU processes via `multiprocessing`.
- **GPU** — batches every pixel of the image into a single set of GPU tensor operations (a custom batched Levenberg–Marquardt solver built on PyTorch), instead of looping pixel by pixel. This only pays off because thousands of pixels are the *same* small fitting problem solved in parallel; a single curve gets no benefit from a GPU, which is why the **overall/summary curve fit always runs on CPU** in both modes — only the per-pixel step is swapped out.

The GPU option is automatically detected at startup:

- If a CUDA-capable GPU **and** a CUDA-enabled build of PyTorch are found, GPU becomes selectable and its tooltip shows the detected device name.
- Otherwise the GPU option is grayed out, with a tooltip explaining why (no GPU / no CUDA-enabled torch installed). The backend silently stays on CPU — nothing breaks if GPU is unavailable.
- **Phasor is unaffected by this setting.** It is a direct Fourier transform, not an iterative fit, and is already cheap enough on CPU.

Practical notes:

- On CPU, the current implementation processes roughly a 1,000-pixel image in ~5 seconds. The GPU backend (when available and selected) processes a 200,000-pixel image in well under a minute for both Tail Fit and Reconvolution, by batching all pixels together instead of looping.
- GPU mode currently requires `tail_grid_enable_for_pixels = False` (the per-pixel adaptive grid search); if that advanced option is enabled together with GPU, processing raises a clear error asking you to disable one of the two.
- Expect GPU per-pixel results to match CPU within roughly 0.1% for Tail Fit and a few percent for Reconvolution (see [Fitting strategy](#6-fitting-strategy) and [Reconvolution (IRF deconvolution)](#4-reconvolution-irf-deconvolution)) — the two solvers are numerically different (batched Levenberg–Marquardt vs. SciPy's trust-region solver), so pixel-level agreement is close but not bit-identical.
- If you built the app yourself and the GPU option stays grayed out even though you have a CUDA GPU and `pip install torch` succeeded, see [FAQ](#faq).

### 5. FLIM Processing Panel

<div align=center>
<img src="./img/FLIM processing Panel.png" alt="FLIM processing panel">
</div>

The FLIM processing panel has three tabs, always evaluated left to right: **Phasor**, **Tail Fit**, and **Reconvolution** (below the toolbar shown above). All three share the same file list, image loading rules, and results table; each tab writes into its own column of the table (`Phasor τφ`, `Tail Fit τ`, `Reconvolution τ`) so you can run more than one method on the same batch and compare directly.

1. **Load File / Load Folder** — TIFF upload rules mirror those of the ROI panel. When you add a folder, every target file inside (including subfolders) is queued.
2. **Compute** — the CPU/GPU backend dropdown; see [Compute Backend: CPU / GPU](#4-compute-backend-cpu--gpu).
3. **Save All / Clear List** — **Save All** exports results for every processed file using the active tab's settings (see the tab sections below); **Clear List** removes all uploaded TIFF files. Both stay disabled until at least one file is queued.
4. **File list** — one row per queued file (name, path, image size), with `Phasor τφ`, `Tail Fit τ`, and `Reconvolution τ` columns filled in as each method finishes. Click a filled-in cell to open that file's detail dialog — see [Fitting/Phasor Details Panel](#6-fittingphasor-details-panel).

#### 5a. Phasor tab

<div align=center>
<img src="./img/Phasor Panel.png" alt="Phasor tab">
</div>

Phasor analysis maps each pixel's decay to a point on the universal semicircle via a discrete Fourier transform — no iterative fitting, no initial-value sensitivity. See [Phasor analysis](#1-phasor-analysis) for the underlying math.

1. **IRF Calibration (optional)** — click **Load IRF File...** to load a reference IRF (same accepted formats as Reconvolution's IRF loader, below) and calibrate out the instrument's own phase delay/modulation. Without an IRF, phasor coordinates are still valid but uncalibrated — the whole point cloud is rotated/scaled by an arbitrary, instrument-specific amount, so **absolute** phase/modulation lifetimes will look wrong (a point landing in an unexpected quadrant, or a negative-looking S coordinate, is the classic symptom of skipping this step) even though relative comparisons between pixels/images stay meaningful.
2. **Frequency / Harmonic / Median Filter** — set **Frequency** (MHz) and **Harmonic** (`n`, default 1 — the multiple of the base frequency used for the G/S projection; raise it to spread out short-lifetime pixels that otherwise cluster near the same point on the circle, or to cross-check whether a decay deviates from single-exponential — see [Phasor analysis](#1-phasor-analysis)). An optional **Median Filter** smooths spatial noise.
3. **Loaded IRF preview** — plots the raw IRF reference curve once loaded (title = the loaded file name); reads "No IRF loaded (phasor will be uncalibrated)" otherwise.

**Process** computes per-pixel phasor coordinates for the batch. Clicking a **Phasor τφ** value in the file table opens a dedicated Phasor detail dialog: a hexbin scatter of per-pixel (G, S) with the universal semicircle overlaid, the total-curve phasor position marked, a photon-threshold slider to exclude low-count pixels from the scatter, and a Parameter Details tab — see [6a. Phasor result](#6a-phasor-result).

#### 5b. Tail Fit tab

<div align=center>
<img src="./img/Tail Fit Panel.png" alt="Tail Fit tab">
</div>

1. **Selecting Tail Data** — chooses the tail-fitting strategy:
   - **Custom** (fixed index): Specify the starting frame relative to the peak intensity and fit the decay tail from that point (default: 1 frame past the peak).
   - **Fraction** (relative window): Automatically starts the fit at a given fraction (for example, 80%) of the decay curve after the peak.
   - **Auto** (adaptive tail-window grid search, default): Scans tail start times from 0.5–2.5 ns in 0.25 ns steps and intensity thresholds from 0.20–0.60 in 0.10 steps, evaluates each combination with `_select_tail_data`, and picks the most stable tail. For overall or ROI fitting the method allows the background to vary within ±3 σ_tail, limits IRLS to 8 iterations, and uses a 1e-4 convergence tolerance. Pixel-level fitting defaults to a fixed 1.0 ns start and a 0.30 intensity threshold for speed, but automatically falls back to the "80% after peak" split when fewer than `min_tail_points` (default 5) remain. This adaptive strategy is the most robust choice under noise or background bias.
2. **Frequency / Components / Median Filter / Roll Peak** — the excitation **Frequency** (e.g., 40 MHz), the number of exponential **Components** (1 component is the most stable default; higher counts are supported but can degenerate to near-duplicate lifetimes, especially under GPU batching — validate against the CPU path before trusting a 3-component GPU fit), an optional **Median Filter** for spatial smoothing (typically disabled to preserve pixel detail), and **Roll Peak (wraparound)** with its **Data after peak** percentage: an optional pre-processing step that circularly shifts the *entire* decay curve so a target percentage of counts falls after the peak, computing one shift from the summed (total) curve and applying it identically to every pixel before tail fitting. Useful when the peak sits too close to the end of the acquisition window for a stable tail window; disabled by default.
3. **Jet / Intensity** — the **Jet** panel controls the colormap min/max lifetimes (default min 0, max equals the global max lifetime). The **Intensity** panel defines the minimum and maximum intensity thresholds (default min 0, max equals the global max intensity). Pixels below the minimum are excluded from the global fit and shown as black; those above the maximum saturate at 100. These settings also define the outputs saved via **Save All**, and stay in sync with the same controls inside the [6b. Tail Fit result](#6b-tail-fit-result) dialog.

The file table displays the overall lifetime estimated from each image's decay after applying the intensity threshold. Changing the minimum intensity threshold updates these lifetimes, and clicking a value opens the detailed view (see [Fitting/Phasor Details Panel](#6-fittingphasor-details-panel)).

#### 5c. Reconvolution tab

<div align=center>
<img src="./img/Reconvolution Panel.png" alt="Reconvolution tab">
</div>

Reconvolution fits the decay against the instrument response function (IRF) instead of a pure exponential tail, recovering lifetimes even when the decay is not clean of instrument broadening — see [Reconvolution (IRF deconvolution)](#4-reconvolution-irf-deconvolution) for the model and workflow.

1. **Load IRF File...** — loads a reference IRF curve, required before processing. Accepted inputs: a TIFF decay stack in the same format as the sample data (summed over all pixels), or a two-column text/ASCII file (`time[s]  counts`; tab/comma/space-separated, with or without a header row; the time column is read in seconds and converted internally to ns). The IRF status label confirms what was loaded.
2. **Frequency / Components** — set **Frequency** (MHz) and **Components**, matching your acquisition.
3. **Jet / Intensity** — same meaning and behavior as the [Tail Fit tab](#5b-tail-fit-tab)'s Jet/Intensity panel, kept as an independent range from Tail Fit's since reconvolution lifetimes can sit on a different scale; stays in sync with the same controls inside the [Reconvolution result](#6c-reconvolution-result) dialog.
4. **Loaded IRF preview** — plots the raw IRF reference curve once loaded (title = the loaded file name); reads "No IRF loaded" otherwise.

Click **Process (Total Curve)** (top right, not boxed) to run the batch — despite the button's name, this also fits every pixel (see below); the wording just emphasizes that the expensive multi-start/global search only runs once, on the summed curve. Clicking a **Reconvolution τ** value in the file table opens the same Fitting Details dialog used by Tail Fit (Fitting Curve / Lifetime Matrix / Parameter Details tabs) — see [6c. Reconvolution result](#6c-reconvolution-result).

### 6. Fitting/Phasor Details Panel

Clicking any lifetime value in the file list opens a details panel for that file. For **Phasor**, it is a two-tab dialog (Phasor Plot / Parameter Details). For **Tail Fit** and **Reconvolution**, it is a three-tab dialog instead (Fitting Curve / Lifetime Matrix / Parameter Details) — identical in layout between the two, differing only in what each tab shows.

#### 6a. Phasor result

<div align=center>
<img src="./img/Phasor Result Panel.png" alt="Phasor result panel">
</div>

Left — **Phasor Plot**: the per-pixel (G, S) hexbin scatter with the universal semicircle overlaid and the total-curve phasor position marked (labeled "Total curve" in the legend); the **Min photons per pixel** slider excludes low-count pixels from the scatter; **Save phasor plot** exports the figure.
Right — **Parameter Details**: file name, harmonic, laser repetition rate, IRF calibration status, total-curve (G, S) (raw and calibrated), modulation `M`, phase angle `φ`, derived phase/modulation lifetimes `τ_φ`/`τ_mod`, and the per-pixel yield (pixels above the photon threshold vs. total). **Save parameter details** exports this text.

#### 6b. Tail Fit result

<div align=center>
<img src="./img/Tail Fit Result Panel.png" alt="Tail Fit result panel">
</div>

This panel contains three tabs: the overall fluorescence decay fit curve (**Fitting Curve**), the fluorescence lifetime matrix and distribution (**Lifetime Matrix**), and detailed parameter text (**Parameter Details**).

- **Fitting Curve**: pre-tail data (gray) vs. tail data (blue) against the fitted curve, with a dashed marker at the tail start time; an inset annotates `τ_int`/`τ_amp`, `χ²`, the component count `n`, the background `bkg`, and `tail start`. **Save the decay curve** exports the figure.
- **Lifetime Matrix**: three subplots side by side — the per-pixel **Lifetime map** (Jet colormap), the **Error map** (`log(χ²+1)` per pixel), and **Lifetime Distribution with KDE** (histogram + kernel-density estimate with the peak lifetime annotated; pixels with `tau` NaN or ≤ the fit's own lower bound are excluded, see the [FAQ](#faq)). The **Lifetime range** Minimum/Maximum sliders set the Jet colormap bounds shown here. **Save lifetime matrix / Save error matrix / Save lifetime distribution** export each subplot individually.
- **Parameter Details**: file name, intensity-weighted (`τ_av_int`) and amplitude-weighted (`τ_av_amp`) lifetimes, reduced `χ²`, processing status, the total-curve fit's tail time shift and background, then per-component amplitude/lifetime/fraction/intensity-score, and derived totals (`I_sum`, `A_sum`). **Save parameter details** exports this text.

All three tabs share the same **Intensity** Min/Max sliders at the bottom of the dialog: pixels below Min are excluded from the (re-)fit and shown black; pixels above Max saturate. **Save global parameters and close** persists the current Jet/Intensity ranges and syncs them back to the Tail Fit tab's own [Jet/Intensity panel](#5b-tail-fit-tab).

#### 6c. Reconvolution result

<div align=center>
<img src="./img/Reconvolution Result Panel.png" alt="Reconvolution result panel">
</div>

Same three-tab layout as [6b. Tail Fit result](#6b-tail-fit-result) (Fitting Curve / Lifetime Matrix / Parameter Details), and the same shared Intensity sliders + **Save global parameters and close** behavior (syncing back to the Reconvolution tab's own [Jet/Intensity panel](#5c-reconvolution-tab)). It differs only in content: the **Fitting Curve** shows the full IRF-deconvolved rise-and-decay curve rather than a tail-only segment, and **Parameter Details** additionally reports the IRF's fitted time shift and background alongside the component parameters.

### 7. Exporting FLIM Results

<div align=center>
<img src="./img/FLIM processing results export 1.png" alt="Result export 1">
</div>

<div align=center>
<img src="./img/FLIM processing results export 2.png" alt="Result export 2">
</div>

**Save All** writes every processed TIFF's outputs using the active Jet and Intensity settings, for whichever tab you ran (Phasor / Tail Fit / Reconvolution). A folder named after each TIFF is created next to the source file, containing:

- Pseudocolor lifetime images.
- Parameter logs (TXT).
- Raw lifetime/error matrices (CSV).

## Algorithm Fundamentals and Code Mapping

### 1. Phasor analysis

Phasor analysis (`FLIMAnalyzer.analyze_tiff_file_phasor`) transforms each pixel's decay into a point on the phasor plane via a discrete Fourier transform at the laser repetition frequency — a direct, closed-form computation with no iterative fitting and no initial-value sensitivity.

- **Transform** (`_phasor_coords`): for harmonic `n` (GUI: **Harmonic**) and angular frequency `ω = 2π / T` (T = laser repetition period, from **Frequency**),

  `G = Σᵢ yᵢ·cos(nωtᵢ) / Σᵢ yᵢ`,  `S = Σᵢ yᵢ·sin(nωtᵢ) / Σᵢ yᵢ`

  A single-exponential decay lands exactly on the universal semicircle `G² + S² = G` (`0 ≤ G ≤ 1`, `S ≥ 0`); a multi-exponential decay lands at the intensity-weighted linear combination of its components' phasor positions, inside the semicircle.
- **IRF calibration** (`_phasor_calibration_factor` / `_apply_phasor_calibration`, optional): since the measured decay is the true decay convolved with the IRF, and the phasor transform is (up to normalization) a discrete Fourier transform, convolution becomes complex multiplication in phasor space: `Z_measured = Z_IRF · Z_true`. Given a measured IRF reference, the true, calibrated phasor is recovered exactly via complex division: `Z_true = Z_measured / Z_IRF`. Skipping this step still produces a valid, self-consistent phasor plot, just rotated/scaled by the instrument's own uncorrected phase delay and modulation — see the note in the [Phasor tab](#5a-phasor-tab) section.
- **Derived lifetimes** (`_phasor_derived_taus`): from the (calibrated or raw) phasor position, `φ = atan2(S, G)` and `M = |Z| = √(G²+S²)` give the phase lifetime `τ_φ = tan(φ) / (nω)` and the modulation lifetime `τ_M = √(1/M² − 1) / (nω)`. For a single exponential, `τ_φ = τ_M` exactly; the gap between them for a given pixel is itself a diagnostic for how far that pixel's decay deviates from single-exponential.

### 2. Signal model

The tail-fitting path emphasizes **tail fitting**: after the decay peak, a subset of samples is fit with an n-component exponential model (`FLIMAnalyzer._flim_model`, tail-fit branch):

`y(t) = Σᵢ Aᵢ · exp(−(t − shift_tail) / τᵢ) + Bkgr`  (for `t ≥ shift_tail`; zero contribution before it)

- `FLIMAnalyzer._select_tail_data` determines the default starting index (~80% past the peak) and applies user overrides for time gates or thresholds.
- The constant background term `Bkgr` is estimated from the tail median and either fixed or slightly relaxed inside `_fit_pixel`. `shift_tail` (default 0) lets the model's own time origin move independently of the tail-window start.

### 3. Tail-window strategies

`FLIMAnalyzer._select_tail_data` underpins every tail-fit mode exposed through **FLIM processing → Tail Fit**. The GUI options map to the following logic:

- **Auto (default)**: Adaptive grid search scanning tail start times (0.5–2.5 ns in 0.25 ns steps) and normalized intensity thresholds (0.20–0.60 in 0.10 steps). Each combination is tested and ranked by residual robustness.
  - The winning window allows the background to drift within ±3 σ_tail and caps IRLS iterations at 8 with a 1e-4 tolerance to keep the solution stable even with noise or background bias.
  - Pixel-level fits default to a fixed 1.0 ns start and a 0.30 threshold for speed, and fall back to the "80% after peak" split when fewer than `min_tail_points` (default 5) survive.
  - This is the recommended strategy unless a specific experiment requires manual gating.
- **Fraction**: Uses `fraction_start_index` to start fitting at a fixed fraction after the peak—useful when lifetimes are known to cluster in the tail.
- **Custom**: Honors `custom_start_index`, allowing manual gating relative to the peak.

GUI controls map to code parameters as follows:

| Code parameter | GUI control | Purpose |
| --- | --- | --- |
| `use_tail_fit` | Tail Fit toggle | Enables the `_select_tail_data` pipeline |
| `tail_method` | Tail method dropdown (Auto/Fraction/Custom) | Selects the strategy |
| `tgate_ns`, `frac_below_peak` | Advanced sliders | Adjust the default time gate and amplitude cutoff |
| `fraction_start_index`, `custom_start_index` | Numeric inputs | Provide explicit values for fraction/custom modes |
| `peak_roll_enable`, `peak_roll_target_pct` | Roll Peak (wraparound) | Circularly shift the decay so a target % of counts falls after the peak, before tail selection |
| `backend` | Compute: CPU/GPU | Selects the per-pixel solver (see [Compute Backend](#4-compute-backend-cpu--gpu)) |

### 4. Reconvolution (IRF deconvolution)

Reconvolution fits the measured decay directly against the instrument response function (IRF), instead of assuming a clean exponential tail — recovering lifetimes even when the IRF significantly broadens/delays the observed decay.

- **Model** (`FLIMAnalyzer._flim_model`, reconvolution branch): the fitted curve is

  `y(t) = (IRF_shifted ⊛ decay)(t) · Δt + Bkgr`, where `IRF_shifted(t) = IRF(t − shift_IRF) + Bkgr_IRF`

  and `decay(t) = Σᵢ Aᵢ · exp(−t / τᵢ)` is the same n-component exponential model used by tail fitting. The convolution is evaluated with `scipy.signal.fftconvolve`. Free parameters include the per-component `A`/`τ`, an overall background `Bkgr`, and the IRF's own time shift (`shift_IRF`) and background offset (`Bkgr_IRF`), which absorb small IRF-measurement imperfections.
- **IRF input** (`load_irf_from_tiff` / `load_irf_from_text`): a summed decay stack from a TIFF (same format as sample data) or a two-column `time[s] counts` text file, resampled onto the sample's own time axis via linear interpolation.
- **Workflow** (`analyze_tiff_file_reconvolution`): the summed/total decay curve is fit first with a multi-start (and, for ≥3 components, global) search for robustness; its converged parameters then seed a single local per-pixel refinement (`_fit_pixel_reconvolution`) — the same seed-then-refine structure tail fitting uses, and the same one that the GPU path batches (see [Fitting strategy](#6-fitting-strategy)). Results share the exact same `results_matrix`/`total_fit_result` shape as tail fitting, so the same visualization, Save All, and Result Detail code paths apply unmodified.

### 5. Parameter initialization

- `_estimate_initial_parameters` (global fit) and `_fit_pixel` (per-pixel fit) use log-linear regression to seed lifetimes and evenly distribute total intensity across components; the same seeding function (with a reconvolution-specific branch) also seeds the IRF deconvolution fit.
- The initial values depend on `n_components`. One or two components remain the most numerically stable choice; higher counts are supported but are more prone to seeding two lifetimes into nearly the same value (see the Tail Fit / Reconvolution sections above).

### 6. Fitting strategy

- **CPU**: `scipy.optimize.least_squares` solves the weighted nonlinear least-squares problem per pixel, modeling Poisson noise to de-emphasize low-count pixels. Distributed across CPU processes via `multiprocessing`.
- **GPU** (optional, see [Compute Backend](#4-compute-backend-cpu--gpu)): `fit/gpu/lm_solver.py` implements a batched, box-constrained Levenberg–Marquardt solver in PyTorch that solves the *same* per-pixel problem for every pixel of the image at once — a numerical (central-difference) Jacobian, Marquardt-scaled per-pixel damping with an inner retry loop before recomputing the Jacobian, and a fixed iteration budget (no per-pixel early exit, since that doesn't parallelize). `fit/gpu/tail_fit.py` and `fit/gpu/reconvolution_fit.py` build the tail-fit and reconvolution models on top of it, mirroring the CPU implementation's tail-window selection, seeding, and residual-weighting logic pixel for pixel. The overall/summary curve fit always stays on CPU (see [Compute Backend](#4-compute-backend-cpu--gpu)) — GPU only replaces the "repeat the same small fit for every pixel" step, which is where large-scale parallelism actually pays off.
- After fitting, diagnostics such as AICc and reduced chi-square (`redchi`) feed into the "Result Detail" dialog.

### 7. Smoothing and robustness

- An optional 3×3 median filter (`_apply_median_filter`) suppresses isolated hot pixels. It is disabled by default.
- Iteratively reweighted least squares (IRLS) parameters—including `c_band_k` and `irls_max_iters`—remain configurable to tune robustness.

## FAQ

- **The GUI will not launch**: Ensure PyQt5 and other GUI dependencies are installed and that you have an active display server.
- **Fits do not converge**: Reduce the number of exponential components, tweak the tail window, or temporarily disable the median filter to inspect raw noise.
- **Results look biased**: Verify that background subtraction is consistent and that batch jobs reuse identical settings across files.
- **Phasor points land in an unexpected quadrant, or S looks negative**: This is expected when no IRF has been loaded on the **Phasor** tab specifically — the phasor plot is still valid but uncalibrated, so it carries the instrument's own arbitrary phase rotation. Load an IRF via the Phasor tab's own **Load IRF File...** button (the Reconvolution tab's IRF is a separate, independent reference) and reprocess.
- **The GPU option in the Compute: dropdown is grayed out**: Either no CUDA-capable NVIDIA GPU was detected, or the installed/bundled PyTorch build has no CUDA support (a plain `pip install torch` can silently install a CPU-only build — install the CUDA-specific build matching your driver's CUDA version instead, e.g. via `--index-url https://download.pytorch.org/whl/cu130`). Hover the grayed-out option for the exact detected reason.
- **GPU was detected while running from source/venv, but not in a packaged .exe**: this points at the packaging step, not your GPU/driver. If you build the app yourself with PyInstaller, run the built exe with `--gpu-check` (prints the detection result and, if unavailable, the specific underlying error) or `--gpu-check-dlls` (tries loading each `torch/lib` DLL individually and reports which one fails and why) to pinpoint the cause. One confirmed real-world cause: a build-time `PATH` addition meant for unrelated standard-library DLLs (e.g. a Conda `Library\bin` directory) can accidentally bundle a stale copy of a Visual C++ runtime DLL (`msvcp140.dll`, `vcomp140.dll`, `vcruntime140(_1).dll`) that shadows the correct, OS-updated one in `System32`, breaking `torch`'s own DLLs at load time (Windows error 1114, "DLL initialization routine failed") — excluding those specific DLLs from the PyInstaller bundle (and letting them resolve from the system instead) fixes it.
- **Tail Fit and GPU together raise an error about per-pixel grid search**: GPU mode does not support `tail_grid_enable_for_pixels=True` (the advanced per-pixel adaptive grid search) — disable that option, or switch back to CPU.

## Contributing and Support

- Report issues (with logs) via the GitHub Issues page when you run into bugs.
- Pull requests for code or documentation improvements are welcome; please open an Issue first to discuss major feature ideas.
- Maintainer contact: `ruoyu.jiang@ntu.edu.sg`.
