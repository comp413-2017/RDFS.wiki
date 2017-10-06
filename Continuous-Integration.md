## Overview

**Continuous integration** allows us to automate several code quality checks into the development workflow. It serves the following purposes:

* Ensure changes do not introduce regressions
* Ensure changes follow style guidelines
* Boost confidence in the quality of code going into the repository
* Reduce probability of accumulating technical debt

`comp413-2017/RDFS` uses [Travis CI](https://travis-ci.org/) for all continuous integration tasks. The build page can be found [here](https://travis-ci.org/comp413-2017/RDFS).

The RDFS CI build does the following:

* Provision the environment and compile the source
* Lint the source
* Run all tests
* Generate and publish documentation

## Environment and Compilation

*For general information about the environment, see the [Environment](https://github.com/comp413-2017/RDFS/wiki/Environment) wiki page.*

If any provision or compilation step is successful, CI will correctly fail the build. It does not make any sense to merge in code that does not compile.

## Lint

*For general information about the linter, see the [Lint](https://github.com/comp413-2017/RDFS/wiki/Lint) wiki page.*

CI will always run the linter on the entire codebase.

The CI build will correctly fail the build if there are lint errors.

## Tests

*For general information about tests, see the [Tests](https://github.com/comp413-2017/RDFS/wiki/Tests) wiki page.*

CI will run all the tests listed in [`test/main.sh`](https://github.com/comp413-2017/RDFS/blob/develop/.ci/test/main.sh).

CI will correctly fail the build if any unit tests fail.

## Documentation

*For general information about the linter, see the [Documentation](https://github.com/comp413-2017/RDFS/wiki/Documentation) wiki page.*

When building on the `develop` branch (and the `develop` branch only), the CI build will automatically generate documentation for that commit and push it to the static documentation site via Github Pages.

CI will never fail the build for the documentation publication step.