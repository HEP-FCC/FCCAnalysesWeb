---
title: "Manual Pages"
description: "Command-line reference for the FCCAnalyses framework"
---

The FCCAnalyses CLI provides the `fccanalysis` command with the following
subcommands. Click a version below to open the full manual pages site, or
click any individual command to go directly to its page.

<div class="man-version-pick">
  <a class="man-ver-btn" href="https://hep-fcc.github.io/FCCAnalyses/man/latest/">Latest</a>
  <a class="man-ver-btn" href="https://hep-fcc.github.io/FCCAnalyses/man/dev/">Dev</a>
</div>

<style>
.man-version-pick { display:flex; gap:10px; margin:1.4em 0 2em; }
.man-ver-btn {
  display:inline-block; padding:7px 22px;
  background:#0079c0; color:#fff !important; border-radius:4px;
  font-weight:600; font-size:0.92em; text-decoration:none !important;
}
.man-ver-btn:hover { background:#005a9c; }
.man-cmd-table { width:100%; border-collapse:collapse; margin:0.6em 0 2em; }
.man-cmd-table th {
  text-align:left; font-size:0.78em; font-weight:600; text-transform:uppercase;
  letter-spacing:0.06em; color:#666; border-bottom:2px solid #ddd; padding:4px 8px;
}
.man-cmd-table td { padding:7px 8px; border-bottom:1px solid #eee; vertical-align:top; }
.man-cmd-table td:first-child { white-space:nowrap; width:1%; }
.man-cmd-table td:first-child a { font-family:monospace; font-size:0.93em; font-weight:600; }
.man-cmd-table td:last-child { color:#444; font-size:0.95em; }
</style>

## Commands

<table class="man-cmd-table">
<thead><tr><th>Command</th><th>Description</th></tr></thead>
<tbody>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis.html">fccanalysis</a></td>
  <td>Main CLI entrypoint — lists all available subcommands and global options.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-run.html">fccanalysis run</a></td>
  <td>Run an analysis stage, looping over EDM4hep input files using ROOT RDataFrame.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-build.html">fccanalysis build</a></td>
  <td>Compile the FCCAnalyses framework from a local source checkout.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-final.html">fccanalysis final</a></td>
  <td>Run the final selection stage and produce histograms from pre-selected files.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-plots.html">fccanalysis plots</a></td>
  <td>Produce publication-quality plots from final-stage histogram files.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-combine.html">fccanalysis combine</a></td>
  <td>Run a statistical combination using the Combine tool.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-pin.html">fccanalysis pin</a></td>
  <td>Pin the Key4hep stack version for reproducible analyses.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-submit.html">fccanalysis submit</a></td>
  <td>Submit analysis jobs to an HTCondor batch system.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-test.html">fccanalysis test</a></td>
  <td>Run the FCCAnalyses test suite.</td>
</tr>
</tbody>
</table>

## Script formats

Each analysis stage reads a Python script with a specific structure.
These pages document the required and optional attributes for each stage.

<table class="man-cmd-table">
<thead><tr><th>Script type</th><th>Description</th></tr></thead>
<tbody>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-script.html">fccanalysis-script</a></td>
  <td>Format reference for the <code>run</code> stage analysis script.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-final-script.html">fccanalysis-final-script</a></td>
  <td>Format reference for the <code>final</code> stage script.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-plots-script.html">fccanalysis-plots-script</a></td>
  <td>Format reference for the <code>plots</code> stage script.</td>
</tr>
<tr>
  <td><a href="https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-combine-script.html">fccanalysis-combine-script</a></td>
  <td>Format reference for the <code>combine</code> stage script.</td>
</tr>
</tbody>
</table>

## Older releases

For the `pre-edm4hep1` release (predating the EDM4hep data model migration),
individual pages are available below.

**Commands**

- [fccanalysis](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis.html)
- [fccanalysis build](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-build.html)
- [fccanalysis test](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-test.html)
- [fccanalysis pin](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-pin.html)
- [fccanalysis run](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-run.html)
- [fccanalysis final](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-final.html)
- [fccanalysis plots](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-plots.html)
- [fccanalysis combine](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-combine.html)

**Script formats**

- [Analysis script](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-script.html)
- [Final script](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-final-script.html)
- [Plots script](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-plots-script.html)
- [Combine script](https://hep-fcc.github.io/FCCAnalyses/man/pre-edm4hep1/fccanalysis-combine-script.html)
