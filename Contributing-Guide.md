Welcome to the contribution guide for **smooth-progress**. This is a simple guide that will tell you the steps necessary for contributing to this project.

### Versioning

smooth-progress follows a versioning system of X.Y.Z

- X: major version number. Should only be incremented by the project maintainer; generally indicates large, substantial additions or code overhaul.
- Y: minor version number. Should be incremented by the project maintainer or trusted collaborators; indicates a new release with a few changes.
- Z: patch number. You should increment this once per pull request.

### Changelog

Keep track of your changes as you make them under `Unreleased` in `CHANGELOG.md`. Changes should be relatively short, with enough description to know what was changed, much like a commit message. You should credit yourself for your change by adding `(@yourname)` after the change description.

An example of a good change description: ```Fixed crash on calling `some_method()`. (@name)```

### Issues & Pull Requests

Issues and pull requests should be opened on the [Codeberg repository](https://codeberg.org/MurdoMaclachlan/smooth_progress). GitHub is a push mirror and generally not monitored. Issues should provide a description of what should be changed, added or fixed. For bug reports, provide the version of smooth-progress you were using, what went wrong, what you were doing when it did, and what you expected to happen.

Pull requests should be opened per-change, NOT per individual commit. Ensure you update the changelog and increment the final digit of the version number before opening your pull request.