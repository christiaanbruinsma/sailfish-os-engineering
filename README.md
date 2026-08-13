# Sailfish OS Engineering

Practical notes, proven workflows and engineering references for Sailfish OS application development.

This repository documents Sailfish OS development as it is actually tested. The goal is to build a reliable engineering reference from verified workflows rather than collect untested instructions.

## Principles

- Prefer verified workflows over theoretical instructions.
- Use official Sailfish OS documentation as the primary reference.
- Record the environment in which a workflow was tested when it affects reproducibility.
- Clearly distinguish verified behavior from assumptions or unverified notes.
- Keep commands reproducible and focused.
- Preserve known caveats and limitations.
- Expand the documentation when a workflow has been tested in practice.

## Documentation

- [SDK Installation](docs/setup/sdk-installation.md)
- [HiDPI Scaling](docs/setup/hidpi-scaling.md)
- [Development](docs/development/README.md)
- [Build](docs/build/README.md)
- [Packaging](docs/packaging/README.md)
- [Troubleshooting](docs/troubleshooting/README.md)
- [Examples](examples/README.md)

## Verification model

- **Verified**: performed successfully in the documented environment.
- **Partially verified**: part of the workflow has been tested, with explicit remaining checks.
- **Unverified**: retained only when clearly marked and useful for future validation.

## License

Documentation is licensed under CC BY 4.0. Source code and example code are licensed under the MIT License unless a file states otherwise. See [LICENSE](LICENSE).
