<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/04e34b9b-8167-4272-9a92-959a691a7a31">
  <img alt="Source Eye" src="https://github.com/user-attachments/assets/694ddb9a-e060-49fe-8512-14f2ac8ca01c">
</picture>

---

Source Eye is an open source orchestrator for security scanners. It runs scanners on your commits, keeps one deduplicated set of findings, decides whether a change may merge, and signs that decision.

> **Status: design phase.** The architecture is being defined and there is nothing to install yet.

## What it will do

- **Check pull requests** through a GitHub App, with one check run per pull request.
- **Run in CI** through a command-line tool.
- **Treat every scanner the same way**, so findings, severity and exceptions work alike whichever tool reported them.
- **Explain every decision**, including which findings block a change and why.
- **Run on your own infrastructure**, without tying you to one vendor.

## Repositories

| Repository | What it holds |
|---|---|
| `source-eye` | The application: the server, the command-line tool and the workers |
| `source-eye-catalog` | The official scanner catalog: one folder for each scanner |

To work on the application, start in `source-eye`. To add or update a scanner, start in `source-eye-catalog`.

## Getting started

To be completed.

## Documentation

To be completed.

## Roadmap

To be completed.

## Contributing

To be completed.

## Security

How to report a vulnerability: to be completed.

## Community and support

To be completed.

## License

Each repository has its own `LICENSE` file.
