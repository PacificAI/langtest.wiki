Every new submitted code should come with test cases. We use `unittest` to accomplish this. Check the `tests/` directory to look for examples.


To run all tests after developing a new feature, do the following from the root dir of this repo:

1. `git checkout name-of-branch-where-you-created-new-feature`

2. `pip install -e .`

3. `python -m unittest discover -s ./tests`


To run a specific test, do the following from the root dir of this repo:

1. `git checkout name-of-branch-where-you-created-new-feature`

2. `pip install -e .`

3. `python -m unittest test.name_of_your_test_file.NameOfTestClass`