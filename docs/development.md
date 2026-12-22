[Back to the README](../README.md)

# Development

```bash
git clone https://github.com/NatLee/blur-generator.git
cd blur-generator
pip install -e . pytest
pytest tests
```

`tox -e py` runs the same tests and also checks that the source package contains every file.
GitHub Actions runs them on Python 3.7 to 3.14 on Linux, and on Python 3.14 on Windows and macOS.

The pictures in the README and in `docs/` are real output of the tool. To make them again after a change, run
`python scripts/make_readme_images.py` from the root of the repository.

The [cover source](images/readme/cover.svg) combines those existing examples with editable typography.
See the [source and export notes](images/readme/cover-source.md) to update the cover.
