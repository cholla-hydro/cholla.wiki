# Making a Pull Request

## Checks to Run 

Before making a PR please run `clang-format`, `clang-tidy`, and the tests to verify your code is properly formatted and without major errors. 

### Tests

Instructions for running the tests can be found in the [Testing](Testing) page. 

## Clang Tools

### Installation

`Clang-tidy` and `clang-format` can be installed via Homebrew on macOS. On Linux the Clang tools can be installed by following the instructions on the [LLVM Packages page](https://apt.llvm.org). You can also use our [Docker images](https://hub.docker.com/r/chollahydro/cholla) that have the tools installed or refer to the DockerFiles in the `docker` subdirectory of Cholla for installation details on Ubuntu. Both `clang-format` and `clang-tidy` can be integrated into most common IDEs/editors reasonably easily. Once installed make sure that the clang tools are on your path. You can do this on C-3PO by adding `export PATH="/usr/lib/llvm-15/bin:$PATH"` to your `.bashrc` or similar file for you shell.

Currently Cholla has been tested with v15 of the Clang tools. Later versions should work but earlier versions may not.

### Clang Format

`clang-format` can be run on the entire codebase either by running the `tools/clang-format_runner.sh` script or running `make format`. This can be added as a precommit hook by running `echo "make format" >> [PATH_TO_CHOLLA]/.git/hooks/pre-commit`.

### Clang Tidy

`clang-tidy` can be run by running `make tidy`. Note that it can take 5-10 minutes to run and possibly longer on a single core machine. By default `make tidy` runs three instances of `clang-tidy` in parallel, one each for the C, C++, and CUDA files. It then writes the results to three files named `tidy_results_c.log`, `tidy_results_cpp.log`, and `tidy_results_gpu.log`, 

Extra arguments can be passed to clang tidy with the `CLANG_TIDY_ARGS` make variables. This can be used to run only a single check or subset of checks. Example: `make tidy TYPE=hydro CLANG_TIDY_ARGS="--checks=-*,bugprone-assignment-in-if-condition --list-checks"` runs clang tidy on all files with the hydro build, turns off all checks (the `-*`) then enables the `bugprone-assignment-in-if-condition` check and lists all checks to be run without actually running any of them (the `--list-checks`).

To only run `clang-tidy` on certain files you must use the `TIDY_FILES` make variable. Note that you must use the same path for the file that Make uses (e.g. `src/main.cpp` not `main.cpp`) and multiple files must be separated by a space with the whole list in quote marks. Examples:
- `make tidy TIDY_FILES="src/main.cpp src/riemann_solvers/hlld_cuda.cu"` will run clang-tidy on `main.cpp` and `hlld_cuda.cu`
- `make tidy TIDY_FILES="$(git diff --name-only HEAD HEAD~N)"` will run clang-tidy on all files that were changed in the last N commits 
- `make tidy TIDY_FILES="$(git diff --name-only HEAD $(git merge-base ROOT_BRANCH $(git branch --show-current)))"` will run clang-tidy on all files changed since this branch branched off of `ROOT_BRANCH`