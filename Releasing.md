# Release Steps 📮 

## 1. Pre-release steps to follow
1. Edit the version name in the `setup.py` file
2. Test installing your package locally by running `pip install -e .` from the project's root directory
3. If install is successful, run unit tests in release branch
4. If all tests pass, upload the beta release or release candidate to PyPI (steps detailed below)
5. Test & use your release with `pip install nlptest==version-name --pre` (don't forget the `--pre` flag)
6. Iterate as many times as necessary. If satisfied with release tests, proceed to stable release.

## 2. Stable release steps to follow
1. Edit the version name in the `setup.py` file
2. Test installing your package locally by running `pip install -e .` from the project's root directory
3. If install is successful, run unit tests in release branch
4. If all tests pass, upload the stable release to PyPI (steps detailed below) - **⚠️ overwriting a release is basically impossible, so at this point you should be certain your package is fully functioning before uploading it**
5. Test & use your release with `pip install nlptest==version-name` 
6. Create a new release on GitHub repo with release notes (steps detailed below)
7. Announce release on socials

# Guidelines

## 1. Preparing a release

### Version naming
Semantic Versioning guidelines are as follows: `MAJOR.MINOR.PATCH-IDENTIFIER.NUMBER`

Examples:
- Beta release: `version="1.0.0-beta.1"`
- Release candidate: `version="1.0.0-rc.1"`
- Stable release: `version="1.0.0"`

This naming convention applies to both the PyPI uploads and the GitHub release tag names.

### Branches
Releases should be made from `release/` branches. Once the stable release is up and running on PyPI, the `release/` branch can be merged into `main`.


## 2. Uploading the release to PyPI

**Step 1: Package the nlptest Python package**

In the project's root directory, run:
```
python setup.py sdist bdist_wheel
```

This command creates a dist directory containing source distribution (`.tar.gz`) and wheel distribution (`.whl`) files.

**Step 2: Upload the nlptest package to PyPI**

Use twine to upload your package to PyPI:
```
twine upload dist/*
```

You'll be prompted to enter your PyPI username and password.

## 3. Creating a release on GitHub
**Step 1: Create a new tag name**
This should be the version name. Example: `1.0.0`

**Step 2: Pick the target branch**
For a stable release, this should be `main`.

**Step 3: Give it a title**
This should be in the following format: `John Snow Labs NLP Test 1.0.0`

**Step 4: Write release notes**
This has to be done well before the release is created. [Here is an example](https://github.com/JohnSnowLabs/spark-nlp/releases/tag/4.3.2) of good release notes.

**Step 5: Tick off "Create a discussion for this release"**

**Step 6: Publish release**
