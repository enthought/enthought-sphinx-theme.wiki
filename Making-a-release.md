The release procedure for this repository is straightforward, and we tend to release straight from the main branch.

* Make a PR to update the version number in `setup.py` and the changelog; merge after review.
* Make sure your local branch is up to date: do a `git pull` if necessary.
* Tag the release with an annotated tag: `git tag -a 0.8.0 -m "Release version 0.8.0 of the Enthought Sphinx Theme"`
* Push the tag: `git push --tags`
* Publish the release on GitHub (https://github.com/enthought/enthought-sphinx-theme/releases)
* Create a Python 3.8 environment (either a venv or an EDM environment)
* Install `twine` and `build` into that environment with `pip install twine build`
* Run `python -m build`. This should put a wheel and sdist in the `dist/` directory.
* Run `twine check dist/*`; address any issues.
* If the previous command produced no issues, run `twine upload dist/*`. You'll need to provide suitable username and token/password for the upload.



