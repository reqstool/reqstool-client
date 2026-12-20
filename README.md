<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reqstool/reqstool.github.io/main/brand/reqstool-lockup-dark.svg">
    <img alt="reqstool" src="https://raw.githubusercontent.com/reqstool/reqstool.github.io/main/brand/reqstool-lockup-light.svg" height="72">
  </picture>
</p>

[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-client?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-client/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-client?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-client/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-client?style=for-the-badge&logo=opensourceinitiative)](https://opensource.org/license/mit/)
[![Build](https://img.shields.io/github/actions/workflow/status/reqstool/reqstool-client/build.yml?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-client/actions/workflows/build.yml)
[![Documentation](https://img.shields.io/badge/Documentation-blue?style=for-the-badge)](https://reqstool.github.io/reqstool-client/)
[![GitHub Discussions](https://img.shields.io/github/discussions/reqstool/reqstool-client?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-client/discussions)

# reqstool client

Requirements traceability for developers and AI agents, from requirement to code to passing test.

The reqstool client reads your requirements, the annotations in your code and your test results. It reports which requirements are done, writes reports, exports the data, and serves it to editors and AI agents through an LSP server and an MCP server.

## Installation

You need Python 3.13 or later.

```bash
pipx install reqstool
reqstool --version
```

## Example

Check the status of a dataset, and fail the pipeline when a requirement is incomplete:

```bash
reqstool status local -p docs/reqstool
reqstool status --check-all-reqs-met local -p docs/reqstool
```

`status` exits with 0 by default. With `--check-all-reqs-met` it exits with 200 when a requirement is incomplete.

Write a report, export the data, or start the servers:

```bash
reqstool report --format markdown local -p docs/reqstool -o report.md
reqstool export local -p docs/reqstool -o export.json
reqstool mcp local -p docs/reqstool
reqstool lsp
```

## Documentation

See the [client documentation](https://reqstool.github.io/reqstool-client/) for every command and location, the MCP tools and the LSP features. [Getting started](https://reqstool.github.io/reqstool/getting-started.html) shows how to add reqstool to a Java, Python or TypeScript project.

## Contributing

See the organization-wide [CONTRIBUTING.md](https://github.com/reqstool/.github/blob/main/CONTRIBUTING.md) and the [CONTRIBUTING.md](CONTRIBUTING.md) of this repository.

## License

MIT License.
