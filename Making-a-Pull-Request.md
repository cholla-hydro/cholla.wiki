# Making a Pull Request

## Checks to Run 

Before making a PR please run `clang-format`, `clang-tidy`, and the tests to verify your code is properly formatted and without major errors. Instructions for running the tests can be found in the [Testing](Testing) page. `Clang-tidy` and `clang-format` can be installed via Homebrew on macOS. On Linux the Clang tools can be installed by following the instructions on the [LLVM Packages page](https://apt.llvm.org). You can also use our [Docker images](https://hub.docker.com/r/chollahydro/cholla) that have the tools installed or refer to the DockerFiles in the `docker` subdirectory of Cholla for installation details on Ubuntu. Both `clang-format` and `clang-tidy` can be integrated into most common IDEs/editors reasonably easily.