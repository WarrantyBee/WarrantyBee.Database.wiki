First off, thank you for considering contributing to the WarrantyBee Database project! Your help is greatly appreciated.

This document provides some guidelines for contributing to this project. Please feel free to propose changes to this document in a pull request.

## How Can I Contribute?

There are many ways to contribute, from writing documentation to submitting bug reports and feature requests or writing code which can be incorporated into the main project.

### Reporting Bugs

If you find a bug, please make sure it hasn't already been reported by searching on GitHub under [Issues](https://github.com/your-repo/issues).

If you're unable to find an open issue addressing the problem, [open a new one](https://github.com/your-repo/issues/new). Be sure to include a **title and clear description**, as much relevant information as possible, and a **code sample** or an **executable test case** demonstrating the expected behavior that is not occurring.

### Suggesting Enhancements

If you have an idea for an enhancement, please open an issue to discuss it. This allows us to coordinate our efforts and prevent duplication of work.

## Code Contribution Guidelines

When contributing code, please follow these guidelines:

-   **Follow Existing Conventions:** This project follows a specific structure for organizing files (e.g., `src/tables`, `src/procs`). Please maintain this structure. When adding new tables, procedures, or functions, create the necessary files in the appropriate directories.
-   **SQL Style:** Write clean, readable SQL code. Keep queries and logic in stored procedures and functions where possible.
-   **Documentation:** Update the documentation in the `docs` directory whenever you make changes to the schema, procedures, or functions.
-   **Testing:** If you are adding new functionality, please test it thoroughly to ensure it works as expected.

## Pull Request Process

1.  Ensure any install or build dependencies are removed before the end of the layer when doing a build.
2.  Update the README.md with details of changes to the interface, this includes new environment variables, exposed ports, useful file locations and container parameters.
3.  Increase the version numbers in any examples files and the README.md to the new version that this Pull Request would represent. The versioning scheme we use is [SemVer](http://semver.org/).
4.  You may merge the Pull Request in once you have the sign-off of two other developers, or if you do not have permission to do that, you may request the second reviewer to merge it for you.

## Code of Conduct

This project and everyone participating in it is governed by the [Code of Conduct](https://github.com/WarrantyBee/WarrantyBee.Database/wiki/Code-of-Conduct). By participating, you are expected to uphold this code. Please report unacceptable behavior.
