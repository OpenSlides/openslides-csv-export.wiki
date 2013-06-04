* Check README.rst and its installing instructions, esp. check install link and version number.
* Check setup.py and requirements_production.txt
* Merge all outstanding changes into master branch.
* Setup two commits:
  * Delete '-dev' in the version string, set release date in README.rst.
  * Update version string and reinsert '-dev', set new version number in README.rst, delete release date, update install link for next version.
* Tag the release commit with the version number. Care of the email address of the tagger.
* Build the packages and upload them to openslides.org and PyPI.