# snallo-reqt

Requirements for [snallo](https://github.com/snallo-org/snallo), a messaging app at an early stage.
Everything here is a first draft.

| Where | What |
|---|---|
| [prd/](prd) | The current requirements, in reqT syntax. This is what we have agreed on. |
| [req/](req) | Proposals about future versions: requirements, features, system tests, designs, domain knowledge. |
| [bug/](bug) | Problems to fix in existing versions. |

There are no GitHub issues. A proposal or a bug report is a file, and it arrives as a pull request:
see [CONTRIBUTING.md](CONTRIBUTING.md). The [maintainers](MAINTAINERS.md) decide. Report security problems privately: see [SECURITY.md](SECURITY.md).

## The files in prd/

| File | Content |
|---|---|
| [GOALS.md](prd/GOALS.md) | Users and other stakeholders, and their goals |
| [DOMAIN.md](prd/DOMAIN.md) | Context diagram, terms, user stories and use cases |
| [FEATURES.md](prd/FEATURES.md) | Requirements at product level |
| [QUALITY.md](prd/QUALITY.md) | Security, performance and other qualities, related to features |
| [DESIGN.md](prd/DESIGN.md) | Requirements and decisions at design level |
| [TESTS.md](prd/TESTS.md) | System tests, and what they verify |
| [ROADMAP.md](prd/ROADMAP.md) | Features per future release |
| [DONE.md](prd/DONE.md) | Features per finished release |

Each requirement is defined in one place. Other files refer to it by name: `ROADMAP.md` and `DONE.md` list
the names of features, and `FEATURES.md` says what they mean.

## Syntax

The files use the Markdown subset of [reqT](https://github.com/reqT/reqT-lang): entities, relations and
attributes. Names are in camelCase, for example `Feature: familyChannel`. Use the same names in tests and
commit messages in the code repo, so that code can be traced to requirements.

## License

[BSD 2-Clause](LICENSE)
