To publish a new version of the package, complete the following steps:

First, make sure tests pass:

```sh
git pristine && git submodule update --init
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt

./scripts/sync-tests
./scripts/run-tests

```

Then, create the package:

```sh
python setup.py sdist bdist_wheel
```

**Recommanded**, [test the package](https://packaging.python.org/en/latest/guides/using-testpypi/) on [TestPYPi](https://test.pypi.org/) before publishing.

```sh
twine upload --repository testpypi dist/*
```

Finally, publish the package

```sh
twine upload dist/*
```