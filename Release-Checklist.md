Before a release, the following must be done:

1. Set date in CHANGELOG; check that all authors credited.
2. Update the version of the package in ``setup.py``.
3. Update the version of the module in ``datreant/__init__.py``.

Build both a wheel and a source package:

1. Build wheel with: ``python setup.py bdist_wheel``
2. Build source package with: ``python setup.py sdist``

Test source packages by installing each in a new virtualenv. Run tests.

Submit built packages to PyPI from the top directory with:

    twine upload dist/*

Commit changes, push to `develop`, `master` branches on GitHub. Make a release on GitHub.