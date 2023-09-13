# Making a Pull Request

## Checks to Run 

Before making a PR please run `clang-format`, `clang-tidy`, and the tests to verify your code is properly formatted and without major errors. 

### Tests

Instructions for running the tests can be found in the [Testing](Testing) page. 

## Clang Tools

### Installation

| System | Recommendation| 
| -------|---------------|
| MacOS  | Homebrew      |
| Linux  | [LLVM Packages page](https://apt.llvm.org) |
| Docker | [Docker images](https://hub.docker.com/r/chollahydro/cholla) |
| Summit | ```module load ums/default ums-stf010/default llvm/15.0.0-latest``` |
| Crusher/Frontier | ```module load ums/default ums012/default llvm/16.0.0-20230327``` (Currently unusable due to conflicts with clang-format-15) |
| Unix without root/sudo | ```python -m pip install clang-format==15.0.7 clang-tools --user``` |

Generally the Linux install instructions simplify to 

```bash
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh <version number> all
```

Once installed make sure that the clang tools are on your path. You can typically do this by adding `export PATH="/usr/lib/llvm-<version>/bin:$PATH"` to your `.bashrc` or similar file for your shell. If LLVM was installed in a different location then you will need to add that path instead. 

WARNING: Later versions of clang-format produce different output compared with earlier versions of clang-format, so you must exactly specify the version currently being used in our Actions. Both `clang-format` and `clang-tidy` can be integrated into most common IDEs/editors reasonably easily.

Currently Cholla has been tested with v15 of the Clang tools. Later versions should work but earlier versions may not.

### Clang Format

`clang-format` can be run on the entire codebase either by running the `tools/clang-format_runner.sh` script or running `make format`. This can be added as a precommit hook by running `echo "make format" >> [PATH_TO_CHOLLA]/.git/hooks/pre-commit`.

### Clang Tidy

`clang-tidy` can be run by running `make tidy`. Note that it can take 5-10 minutes to run and possibly longer on a single core machine. By default `make tidy` runs two instances of `clang-tidy` in parallel, one each for the C++ and CUDA files. It then writes the results to two files named `tidy_results_cpp_(MAKE_TYPE).log` and `tidy_results_gpu_(MAKE_TYPE).log`, 

Extra arguments can be passed to clang tidy with the `CLANG_TIDY_ARGS` make variables. This can be used to run only a single check or subset of checks. Example: `make tidy TYPE=hydro CLANG_TIDY_ARGS="--checks=-*,bugprone-assignment-in-if-condition --list-checks"` runs clang tidy on all files with the hydro build, turns off all checks (the `-*`) then enables the `bugprone-assignment-in-if-condition` check and lists all checks to be run without actually running any of them (the `--list-checks`).

To only run `clang-tidy` on certain files you must use the `TIDY_FILES` make variable. Note that you must use the same path for the file that Make uses (e.g. `src/main.cpp` not `main.cpp`) and multiple files must be separated by a space with the whole list in quote marks. Examples:
- `make tidy TIDY_FILES="src/main.cpp src/riemann_solvers/hlld_cuda.cu"` will run clang-tidy on `main.cpp` and `hlld_cuda.cu`
- `make tidy TIDY_FILES="$(git diff --name-only HEAD HEAD~N)"` will run clang-tidy on all files that were changed in the last N commits 
- `make tidy TIDY_FILES="$(git diff --name-only HEAD $(git merge-base ROOT_BRANCH $(git branch --show-current)))"` will run clang-tidy on all files changed since this branch branched off of `ROOT_BRANCH`