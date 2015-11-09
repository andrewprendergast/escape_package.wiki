**How to use**

Requires the following MATLAB toolboxes--

* Curve Fitting Toolbox
* Signal Processing Toolbox
* Statistics Toolbox

Input is a series of points files (.pts) derived from R&D Vision tracking.

Run **initial.m** first, then **batch.m** against the output of **initial.m**

**Planed features**

* Define exclusion criteria as a standalone block (with GUI?) up front instead of repeatedly throughout code
* Incorporate **failure.m** better
* Perform earlier unit conversion
* Autosave datestamped workspace