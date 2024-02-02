When Pull Requests are created and updated, GitHub Actions will run checks on the HEAD of a PR branch.

- eslint (JavaScript style conventions)
- stylelint (CSS)
- dotnet-lint (C# / .NET)

VSCode and other IDEs often have extensions for these linters you can install to see what GitHub would flag.

With the extensions installed, files such as .eslintrc provided in the repo will match what your IDE will check to what GitHub would.