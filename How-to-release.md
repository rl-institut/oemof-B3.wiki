# Content for the release issue

This issue serves as a collection of todos for the release process of v0.0.x. We use oemof's how to release as an orientation (See a boiled-down version of the release todos below): https://github.com/oemof/oemof/wiki/How-to-release

### Preparation
This issue serves as a collection of todos for the release process of v0.0.x. We use oemof's how to release as an orientation (See a boiled-down version of the release todos below): https://github.com/oemof/oemof/wiki/How-to-release

### Preparation
* Finish issues and PRs related to the release https://github.com/rl-institut/oemof-B3/milestones/v0.0.x
* Test the examples
* Keep an eye on open issues that are set to your release but seem to be forgotten.
* [ ] Check that the docs look good. (https://github.com/rl-institut/oemof-B3/pull/251)
* [ ] check headers of python scripts
* [ ] Check fresh installation and run
* [ ] check that oemoflex contains all necessary features/fixes
* [ ] Download raw data from zenodo
* [ ] Should add a line to readme/docs on how to run all scenarios (snakemake -j1 run_all_scenarios).
* [ ] Should mention that debug = true by default.

### Day of release
* Optional: Open a release branch to avoid conflicts with other uses while the release progress.
* [ ] Close "forgotten" issues with a recapitulatory comment or set them to a later release if they are still important.
* Test if it works
  * [ ] Install in a fresh environment
  * [ ] Examples
  * [ ] Scenarios
  * [ ] Plots
  * [ ] Tables
  * [ ] Reports
  * [ ] Check for obsolete snakemake rules/options 
* If you have failing test fix them or postpone the release.
* Check the whatsnew-file 
* Check if the *latest* documentation looks right at readthedocs.
* Change the version number everywhere!!! [TODO] (e.g. from 0.2.1dev to 0.2.1) -> `pyproject.yaml` and `docs/conf.py`
* If everything seems to work, merge the release branch into the main branch. (--no-ff)
* Push your local main branch to the remote.
* Set a [release on github](../releases). Select the **main** branch (default: dev)! A label is set automatically.
* Use `git fetch` to see the label in your local main branch.
* Merge the release branch into the dev branch. (--no-ff)
* Remove the obsolete release branch.
* Prepare the dev branch for further development: Adapt the version number at (e.g. from 0.2.1 to 0.2.2dev). Also add a new whatsnew file and a link in the [whatsnew.rst file](../tree/dev/doc/whats_new.rst). Open the file locally or use the *RAW* button to see the links.
* Edit-Zenodo-entry: Go to Zenodo and add a new version. Update the source code files and version number. Practice on the sandbox of Zenodo if necessary, as the entry cannot be undone.
* Close the release issue with informations for the community and relax 