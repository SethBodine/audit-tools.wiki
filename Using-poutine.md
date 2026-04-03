# Using poutine

Poutine is a security scanner for CI/CD pipeline configurations. It analyses GitHub Actions workflows, GitLab CI, Buildkite, and Azure DevOps pipelines for misconfigurations and supply chain vulnerabilities — including script injection, unpinned actions, excessive permissions, and use of compromised dependencies.

- Scans GitHub Actions, GitLab CI, Buildkite, and Azure DevOps
- Detects script injection, unpinned dependencies, excessive permissions
- Works against a local repository or directly via GitHub/GitLab APIs
- Outputs to table, JSON, and SARIF

## Prepare the Environment

No setup required. Run from the shell.

## Gather Data

### Local Repository

```sh
poutine analyze repo <path>            # e.g. poutine analyze repo .
```

### GitHub Repository (via API)

```sh
export GITHUB_TOKEN=<your-token>
poutine analyze repo <org>/<repo>
```

### All Repositories in a GitHub Organisation

```sh
export GITHUB_TOKEN=<your-token>
poutine analyze org <org-name>
```

### GitLab Repository (via API)

```sh
export GITLAB_TOKEN=<your-token>
poutine analyze repo <namespace>/<project> --scm gitlab
```

### All Repositories in a GitLab Group

```sh
export GITLAB_TOKEN=<your-token>
poutine analyze org <group-name> --scm gitlab
```

### Output to File

```sh
poutine analyze repo . -f json > /output/poutine-results.json
poutine analyze repo . -f sarif > /output/poutine-results.sarif
```

## Known Issues

TBC

## Additional Information

- [GitHub Repo](https://github.com/boostsecurityio/poutine)
