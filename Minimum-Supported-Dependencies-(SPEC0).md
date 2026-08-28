ObsPy commits to follow [SPEC0 ](https://scientific-python.org/specs/spec-0000/)for deciding on the supported dependencies versions for each future major releases.

## What?

SPEC0 is: 
>This SPEC recommends that all projects across the Scientific Python ecosystem adopt a common time-based policy for dropping dependencies. From the perspective of this SPEC, the dependencies in question are core packages as well as older Python versions.

SPEC0 recommends

* Support for Python versions be dropped 3 years after their initial release.
* Support for core package dependencies be dropped 2 years after their initial release.


## Why?

Each dependency version supported by ObsPy requires testing, backporting of new features, bugfixes etc. The bigger the dependency-version list, the bigger the test matrix. Human work, and Continuous Integration (CI) test and builds require resources and time, which are rapidly exploding if the matrix gets too big. 

SPEC0 is endorsed by all ObsPy major dependencies and other significant project: [ipython](https://scientific-python.org/specs/core-projects/ipython), [matplotlib](https://scientific-python.org/specs/core-projects/matplotlib), [networkx](https://scientific-python.org/specs/core-projects/networkx), [numpy](https://scientific-python.org/specs/core-projects/numpy), [scikit-image](https://scientific-python.org/specs/core-projects/scikit-image), [scipy](https://scientific-python.org/specs/core-projects/scipy), [xarray](https://scientific-python.org/specs/core-projects/xarray), [zarr](https://scientific-python.org/specs/core-projects/zarr). Adding ObsPy to the list is therefore a natural move.

## When?

SPEC0 will be applied when preparing a new major or minor release (1.x) but not for maintenance releases (1.x.y). At the time of preparing a new release (e.g. [opening the Issue](Doing-a-new-ObsPy-release)), version numbers will be determined and fixed. Should the release be slightly delayed, the version numbers will remain unchanged.

## How?

A helper script resides in [`/misc/scripts/spec0.py`](https://github.com/obspy/obspy/blob/master/misc/scripts/spec0.py) to check pypi version, release dates and compare them to a planned release date. 