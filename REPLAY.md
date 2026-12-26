# Structured coordinates in xarray

[Commitkin](https://www.commitkin.com) runs downstream tests against library changes.
This historical demo supplies the pandas source for [xarray’s structured-coordinate test](https://github.com/commitkin/demo-xarray).
It compares the GitHub source archives before and after [pandas PR 71337](https://github.com/pandas-dev/pandas/pull/71337).

* Parent — 4ad60042753e96e3917e51b6a8d3bfaf679f9253
* Squash — 5b30baccb8b88313516f3ac37ba6d94a12032d27

The archives omit Git metadata and files marked export-ignore, including the release note.
Each snapshot supplies its own revision and a synthetic development version in
`_version_meson.py`. The same offline Meson setup builds both wheels.
This replay covers one existing test, with xarray’s original warning policy.
