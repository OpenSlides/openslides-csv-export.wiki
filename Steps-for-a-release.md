See https://github.com/OpenSlides/OpenSlides/wiki/Make-Release for further details.

1. Check repository
  * Check `README.rst` and its installing instructions, esp. check install links and version number, also in Changelog section.
  * Check `AUTHORS`, `setup.py`, `MANIFEST.in`, `requirements_production.txt` and `requirements.txt`.
  * Merge all outstanding changes into master branch.

2. Setup release commit and the following commit
  * Create new local branch.
  * Delete `-dev` in the version string in `__init__.py`, set release date in `README.rst` at top and in Changelog section.
  * Create release commit.
  * Update version string  in `__init__.py` and reinsert `-dev`, set new version number in `README.rst`, delete release date, update install link for next version, insert new heading in Changelog section.
  * Create the following commit.
  * Push these two commits to personal upstream, create pull request and merge it.

3. Tag release commit
  * Tag the release commit with the version number. Care of the email address of the tagger.
  * Push the new tag to the upstream repository.

4. Build package
  * Build the package, test and upload it to openslides.org and PyPI.