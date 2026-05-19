# Contributing

When contributing to this repository, please first discuss the change you wish to make via issue, email, or any other method with the owners of this repository before making a change.
Please note we have a [code of conduct](CODE_OF_CONDUCT.md), please follow it in all your interactions with the project.

## Development environment setup

To set up a local development environment, please follow these steps. The commands below mirror the installation flow in the project [README](../README.md).

1. Clone the repository

   ```sh
   git clone https://github.com/OpenBMB/UltraRAG.git
   cd UltraRAG
   ```

2. Install [uv](https://github.com/astral-sh/uv) if you don't have it

   ```sh
   pip install uv
   # or
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

3. Install dependencies

   For most contributions you'll want the full extras so that the retrieval, generation, corpus processing and evaluation modules are all available:

   ```sh
   uv sync --all-extras
   ```

   If you only need a subset, see the per-module `--extra` options in the [README](../README.md#method-1-source-code-installation).

4. Activate the virtual environment

   ```sh
   # Windows CMD
   .venv\Scripts\activate.bat

   # Windows PowerShell
   .venv\Scripts\Activate.ps1

   # macOS / Linux
   source .venv/bin/activate
   ```

5. Verify the installation

   ```sh
   ultrarag run examples/experiments/sayhello.yaml
   ```

   You should see `Hello, UltraRAG v3!` printed to the console.

## Issues and feature requests

You've found a bug in the source code, a mistake in the documentation or maybe you'd like a new feature? You can help us by [submitting an issue on GitHub](https://github.com/OpenBMB/UltraRAG/issues). Before you create an issue, make sure to search the issue archive -- your issue may have already been addressed!

Please try to create bug reports that are:

- _Reproducible._ Include steps to reproduce the problem.
- _Specific._ Include as much detail as possible: which version, what environment, etc.
- _Unique._ Do not duplicate existing opened issues.
- _Scoped to a Single Bug._ One bug per report.

**Even better: Submit a pull request with a fix or new feature!**

### How to submit a Pull Request

1. Search our repository for open or closed
   [Pull Requests](https://github.com/OpenBMB/UltraRAG/pulls)
   that relate to your submission. You don't want to duplicate effort.
2. Fork the project
3. Create your feature branch (`git checkout -b feat/amazing_feature`)
4. Commit your changes (`git commit -m 'feat: add amazing_feature'`) UltraRAG uses [conventional commits](https://www.conventionalcommits.org), so please follow the specification in your commit messages.
5. Push to the branch (`git push origin feat/amazing_feature`)
6. [Open a Pull Request](https://github.com/OpenBMB/UltraRAG/compare?expand=1)