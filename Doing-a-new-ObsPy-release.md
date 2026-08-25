# Doing a New ObsPy Release

Here's a short summary of how to do a new ObsPy release (and properly ;-).

### Make a `"Release X.X.X"` Issue on GitHub

..including the full checklist of TODOs, by copying the [example below](https://github.com/obspy/obspy/wiki/Doing-a-new-ObsPy-release#release-checklist).

### Check that all tests pass on CI

All tests should give a green light for the current branch: classic matrix (python version x OS), min dependencies and also network tests. Make sure to check all.

### Check that all tests pass on your machine

We can't refuse a last check on a user setup! 

So, check that tests work locally on the target branch, also running all network tests (e.g. `$ obspy-runtests --all`).

### Tagging a Release Candidate

Create a git tag for the release, e.g. for a release candidate `1` to version `1.5.1`, and push the tag to the ObsPy upstream repository:

```bash
$ git tag -a '1.5.1rc1' -m '1.5.1rc1'
$ git push --tags
Counting objects: 1, done.
Writing objects: 100% (1/1), 172 bytes | 0 bytes/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To github.com:obspy/obspy
 * [new tag]             1.5.1rc1 -> 1.5.1rc1
```

This tagging will trigger the [CI workflow](https://github.com/obspy/obspy/blob/master/.github/workflows/build_wheels.yml) that builds source distribution ("sdist") and wheels for all "python version x OS". Once built, the files are immediately tested. If successful, the files are uploaded to [TestPyPi](https://test.pypi.org/project/obspy/)

Tell the world the RC files are available for testing in a Comment of the same Issue.

### Make Sure Tests Pass for the Release Candidate Zipball & Wheels

Any testing of the Release Candidate should be done installing the sdist zipball, or the wheels.
Test results for one specific version can be summarized here: http://tests.obspy.org/?version=1.5.1rc1

After going through all the testing outlined below:
 - If some tests still fail, add commits and make a new release candidate and start testing again.
 - If all tests pass, congratulations! You made it through the release cycle alive!

##### Check that tests work locally, also running all network tests

```bash
$ pip uninstall obspy
$ pip install https://github.com/obspy/obspy/files/1391402/obspy-1.5.1rc1.zip
$ obspy-runtests --all  # report test results at the end by confirming with "y"
```

##### Check that `conda` packaging works for the Release Candidates

Create a new branch in https://github.com/obspy/obspy-feedstock/ and create a pull request against https://github.com/conda-forge/obspy-feedstock/ (do **not** push to branches in https://github.com/conda-forge/obspy-feedstock/ directly!! All pushes to that repository will result in any packages built successfully being deployed to https://anaconda.org/conda-forge/obspy immediately and automatically). Compare e.g. https://github.com/conda-forge/obspy-feedstock/pull/11 for the process. For this, in the recipe, point the version to the test.pypi.org website.

### Doing the final release

When everybody is happy about the release candidate, tag the final release version number (e.g 1.5.1), this will trigger again the [CI workflow](https://github.com/obspy/obspy/blob/master/.github/workflows/build_wheels.yml) that builds source distribution ("sdist") and wheels for all "python version x OS". Once built, and successfully tested, the sdist & wheels will be uploaded to [PyPi](https://pypi.org/project/obspy/).

Once files are available on PyPi, you can update the conda-forge "obspy-feedstock" recipe to point back at pypi.org and build the release files.

## Release Checklist

```text
#### Before release
- [ ] **[X.Y.0 only]** Discuss planned release date and update minimum Python and dependency versions accordingly on `master` branch, compare [NEP 29](https://numpy.org/neps/nep-0029-deprecation_policy.html#drop-schedule) and [scipy supported versions](https://docs.scipy.org/doc/scipy/dev/toolchain.html#numpy) (see also [Python release schedule](https://devguide.python.org/versions/)) see #3570
- [ ] `CHANGELOG.txt` complete, every entry references an issue/PR, `CONTRIBUTORS.txt` updated
- [ ] deprecations scheduled for this version actually removed
- [ ] [zenodo](https://zenodo.org/): reserve a DOI pre-release (DOI: **10.5281/zenodo....**) **or** change zenodo release workflow
- [ ] **[X.Y.0 only]** "What's new?" page in the wiki --> https://github.com/obspy/obspy/wiki/What's-New-in-ObsPy-X.Y
- [ ] **[X.Y.0 only]** create `maintenance_X.Y.x` branch
- [ ] full `tests` matrix green on the release branch (network jobs are `continue-on-error`, read them anyway)
- [ ] test wheel building by adding `test_wheels` label to a PR, alternatively test wheel building by tagging a release candidate (source distribution and wheels for release candidates get uploaded to [test.pypi](https://test.pypi.org/project/obspy) if all wheel builds and their test suites succeed)
- [ ] release candidate announced in this issue / on [Discourse](https://discourse.obspy.org/) and tested by others, see https://tests.obspy.org/?version=X.Y.ZrcN
      `pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ obspy==X.Y.ZrcN`

#### To make the release
- [ ] set the [version number and DOI in CHANGELOG.txt](https://github.com/obspy/obspy/blob/master/CHANGELOG.txt), set a git tag, [publish tag as a release](https://github.com/obspy/obspy/tags)
- [ ] source distribution to [pypi](https://pypi.org/project/obspy/) ([done automatically by github actions](https://github.com/obspy/obspy/pull/2943))
- [ ] wheels for all platforms on [pypi](https://pypi.org/project/obspy/) ([done automatically by github actions](https://github.com/obspy/obspy/pull/2943))
- [ ] install from pypi in a fresh environment and run `obspy-runtests --network --report` once
- [ ] [conda packages](https://anaconda.org/conda-forge/obspy/files) built via [conda-forge feedstock](https://github.com/conda-forge/obspy-feedstock/pulls)
- [ ] [zenodo](https://zenodo.org/): upload sdist zipball and finalize release

#### After release
- [ ] Update [docs](https://docs.obspy.org/) once released (should be done automatically, built in gh-actions and [deployed on our server by a bot](https://github.com/obspy/obspy/tree/master/misc/scripts/docs_deploybot)), optionally tar the docs and attach to github release
- [ ] Ensure new [docset](https://docsets.obspy.org) is in place (works automatically through CI)
- [ ] [News entry in the wiki](https://github.com/obspy/obspy/wiki/#news)
- [ ] Update zenodo badge in `README.md` and [wiki sidebar](https://github.com/obspy/obspy/wiki/_Sidebar/_edit)
- [ ] Email to the [announcements mailing list](https://mail.python.org/mailman3/lists/obspy.python.org/)
- [ ] [Discourse announcement](https://discourse.obspy.org/c/announcements/11)
- [ ] [Toot](https://fosstodon.org/@obspy) :elephant:
- [ ] reset CHANGELOG sections on `master` (empty `master` section + new `maintenance_X.Y.x` section)
- [ ] **[X.Y.0 only]** update base branches for all pull requests bumped to X.Y.x to the new branch `maintenance_X.Y.x` (filter those PRs [via github API](https://api.github.com/repos/obspy/obspy/pulls?base=maintenance_1.5.x) or the [pull request search](https://github.com/obspy/obspy/pulls?q=is%3Apr+is%3Aopen+base%3Amaintenance_1.5.x))
- [ ] **[X.Y.0 only]** update base branch for dependabot to `maintenance_X.Y.x` (in `.github/dependabot.yml`)
- [ ] **[X.Y.0 only]** check dependency versions, some old distros we used to support might have gone EOL since the last release, so we might be able to bump minimum dependency versions of e.g. numpy, scipy, matplotlib, ...: see #3087

---
- [ ] Party :tada: (don't tick before all other checkboxes are ticked!)
```
