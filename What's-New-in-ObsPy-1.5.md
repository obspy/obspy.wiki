![Logo](https://user-images.githubusercontent.com/1842780/202715196-d358772e-533e-4fbb-9555-16e0d251d845.png)


This document details significant new features and changes in ObsPy `1.5.0` (DOI for this version: `10.5281/zenodo.19005357`). The [Full Changelog](#full-changelog) at the end is more comprehensive. This release is based on around TODO commits of ca TODO individual contributors over the course of the last 1200 days since the last major release `1.4.0`.

Documentation and resources for this version can (as always) be found at: https://docs.obspy.org

---

> Aside from the occasional change and new feature, there **never was any formal funding** for ObsPy and it has been developed by enthusiastic volunteers, mostly from academia. If you use ObsPy, please consider [acknowledging](https://github.com/obspy/obspy/wiki#acknowledging) us so we can justify investing time into it.

---

## Index

* [Supported Systems](#supported-systems)
* [Updating ObsPy](#updating-obspy)
* [Backwards Incompatible / Breaking Changes / Removals](#backwards-Incompatible--Breaking-Changes--Removals)
* [New Deprecations](#new-deprecations)
* [Notable Changes in IO modules](#notable-changes-in-io-modules)
* [Notable Bug Fixes and Improvements](#notable-bug-fixes-and-improvements)
* [Full Changelog](#full-changelog)

---

### Supported Systems

We officially support the following systems (meaning we test that they work with ObsPy; other versions - especially newer ones, might work, but we cannot guarantee that, upper boundary is basically versions available through `conda-forge` at time of release).

We replaced pkg_resources with importlib for internal plugin handling (compatibility code included for Python 3.8/3.9)

Python modules:

* `Python`: 3.8, 3.9, 3.10, 3.11, 3.12, 3.13, 3.14
* `NumPy`: 1.21.0 - TODO
* `SciPy`: 1.7.0 - TODO
* `matplotlib`: 3.3.0 - TODO
* `cartopy`: 0.20.x - TODO

Supported Operating Systems:

* `Windows`
* `OSX`
* `Linux`
* `Raspberry Pi`

See [test reports for version 1.5.0](https://tests.obspy.org/?version=1.5.0).

⚠️ The next release will drop support for Python 3.8, 3.9 and 3.10.

---

### Updating ObsPy

Updating should be straight-forward. So depending on your installation do

```bash
# Generic Python
#
# For the first time we also have binary wheels for Linux and OSX so
# this now also works without a compiler.
$ pip install -U obspy pytest pytest-json-report
```

```bash
# Anaconda Python Distribution
$ conda update -c conda-forge obspy pytest pytest-json-report
```

..or whatever your package manager of choice needs to be told to update a package.

---

### Backwards Incompatible / Breaking Changes / Removals

TODO

---

### New Deprecations

 * attach_response: TODO
 * NRL: should really be deprecated Warning now: TODO

 * NRL: the client connecting online to NRL is deprecated, since IRIS is moving towards a [new NRL webpage](https://ds.iris.edu/ds/nrl/) that is lacking the easy machine readable navigation info and the [old NRL web page](https://ds.iris.edu/NRL/) is slated for removal in Spring 2023. The NRL client can still be used with a full NRL download from the new NRL web page though.

---

### Notable Changes in IO modules

 * `io.TODO`: TODO

---

###  Notable Bug Fixes and Improvements 

##### Bugs
 * TODO

##### Improvements
 * TODO

---

### Full Changelog

```
TODO
```