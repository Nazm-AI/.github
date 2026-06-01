# .github

This is the **organization-level `.github` repository** for [Nazm-AI](https://github.com/Nazm-AI). It is not a product — it holds the org's public profile and the community-health files that GitHub applies as **defaults** across every Nazm-AI repository.

## What lives here

| Path | Purpose |
|------|---------|
| [`profile/README.md`](profile/README.md) | The public org landing page shown at [github.com/Nazm-AI](https://github.com/Nazm-AI). |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Default Code of Conduct for all repos. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Default contribution guidelines. |
| [`SECURITY.md`](SECURITY.md) | Default security & vulnerability-disclosure policy. |
| [`SUPPORT.md`](SUPPORT.md) | Where to get help. |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Default pull-request template. |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE) | Default issue forms (bug report, feature request). |

## How GitHub uses it

Any file here acts as a **fallback**: if a repository in the Nazm-AI org does not define its own `CONTRIBUTING.md` (or issue templates, etc.), GitHub serves the version from this repo instead. A repository's own files always take precedence — for example, [open-hikmah](https://github.com/Nazm-AI/open-hikmah) ships its own tailored templates, so those win there.

To change what every repo inherits by default, edit the file here.
