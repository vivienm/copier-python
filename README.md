# Python project template

An opinionated [Copier](https://copier.readthedocs.io/en/stable/) template for Python projects managed by [uv](https://docs.astral.sh/uv/).

Generated projects require Python 3.13 or newer (3.15 by default).

## Features

* CLI and autocompletion with [Typer](https://typer.tiangolo.com/).
* Rust extensions with [maturin](https://www.maturin.rs/).
* Pre-configured tools for code formatting, quality analysis, documentation and testing:
  * [ruff](https://docs.astral.sh/ruff/)
  * [ty](https://docs.astral.sh/ty/)
  * [pytest](https://docs.pytest.org/en/stable/) for applications and libraries
  * [sphinx](https://sphinx-doc.org/) ([furo theme](https://pradyunsg.me/furo/))
  * uv audit
* Task automation with [just](https://github.com/casey/just).
* [Nix](https://nixos.org/) flake.
* Support for [GitHub actions](https://github.com/features/actions) and [GitHub pages](https://pages.github.com/).

## Quickstart

First, install [uv](https://docs.astral.sh/uv/) and [Copier 9.19.1 or later](https://copier.readthedocs.io/en/stable/#installation).

Then, to create a new project based on this template, run the following command and fill in the form:

```bash
copier copy 'https://github.com/vivienm/copier-python' path/to/your/project
```

Go to the project directory and initialize a Git repository:

```bash
cd path/to/your/project
git init -b main
```

If you enabled `nix_flake`, use Nix with flakes enabled. [Flakes setup](https://wiki.nixos.org/wiki/Flakes)

On NixOS, set `programs.nix-ld.enable = true;` and apply the system configuration so that tools installed from PyPI, such as Ruff and Just, can run. [Nix-ld setup](https://wiki.nixos.org/wiki/Nix-ld)

Track the generated files and enter the development shell, which provides Python, uv and the development tools (including Rust tools for maturin).

```bash
git add .
nix develop
```

Otherwise, if you chose maturin, install Rust using rustup, then install the required components and development tools:

```bash
rustup component add rustfmt clippy
cargo +stable install --locked cargo-audit
```

If you chose maturin, resolve the Rust dependencies allowed by `Cargo.toml` and format the Rust code:

```bash
cargo generate-lockfile
cargo fmt
```

Resolve and install the dependencies allowed by `pyproject.toml`, format the Python code, and run the checks:

```bash
uv sync
uv run ruff format
uv run just ci
```

For GitHub projects, `uv run just ci` also audits GitHub Actions with zizmor. Run `uv run just zizmor` to run the audit on its own.

If you enabled `nix_flake`, validate the flake after adding the lockfiles to Git. For applications, Nix builds the CLI, runs it with `--help`, and runs pytest if selected. For GitHub projects, Nix runs zizmor offline.

```bash
git add flake.lock uv.lock
nix flake check
```

If you chose GitHub, you can update and pin the workflow actions before the first commit. The Nix development shell includes pinact. For other setups, follow the [pinact installation guide](https://github.com/suzuki-shunsuke/pinact/blob/main/INSTALL.md).

```bash
pinact run --update
```

Review the workflow changes before committing. Updates can include new major versions.

If you enabled `github_pages`, set **Source** to **GitHub Actions** under **Settings → Pages → Build and deployment** in your GitHub repository before the first push to its default branch. The generated workflow publishes the project documentation. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow)

You are now ready to start coding!

Run `git add .` after the setup steps, then commit the project files, including `.copier-answers.yml` and `uv.lock`. Include `Cargo.lock` if you chose maturin and `flake.lock` if you enabled Nix. GitHub Actions requires the dependency lockfiles, and Copier uses `.copier-answers.yml` to update the project.

When you want to update, run the following command from the generated project's directory with a clean working tree.

```bash
copier update --skip-answered
```

After resolving any conflicts, run `uv lock` and commit `uv.lock` with the other changes. If you chose maturin, also run `cargo update --workspace` and commit any changes to `Cargo.lock`.
