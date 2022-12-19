## Testing Manually

To test out new features you developed, do the following from the root dir of this repo:

1. `git checkout name-of-branch-where-you-created-new-feature`

2. `pip install -e .`

3. Start testing manually


## Testing Automatically: Test Cases

**Every new submitted code should come with test cases. We use `unittest` to accomplish this. Check the `tests/` directory to look for examples.**

To run all tests after developing a new feature, do the following from the root dir of this repo:

1. `git checkout name-of-branch-where-you-created-new-feature`

2. `pip install -e .`

3. `python -m unittest discover -s ./tests`

4. Inspect results


To run a specific test, do the following from the root dir of this repo:

1. `git checkout name-of-branch-where-you-created-new-feature`

2. `pip install -e .`

3. `python -m unittest path/to/your_test_file.py`

4. Inspect results