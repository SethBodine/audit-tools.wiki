# Getting Started

`audit-tools` is a container image that bundles cloud security auditing tools into a single, consistent environment. Shell in, authenticate to your cloud provider, and run assessments without managing local dependencies.

## Requirements

- Podman (or Docker)
- Cloud provider credentials
- Minimum 4GB RAM allocated to the container VM

## Install Podman

### macOS

```sh
xcode-select --install
brew install podman
```

### Other operating systems

See the [Podman Install Documentation](https://podman.io/docs/installation).

## Prepare Podman

```sh
podman machine init --now --cpus=4 --memory=4096 \
       --timezone $(curl https://ipapi.co/timezone) --disk-size 50
```

All arguments are optional, but a minimum of 4GB RAM is recommended. Prowler can crash with less.

```sh
podman machine start    # only required if --now was not used above
```
## Start the Container

### Mount ~/Documents as /output

```sh
tmp_fol=$(mktemp -d)
wget https://raw.githubusercontent.com/SethBodine/audit-tools/main/pm-init.sh -O ${tmp_fol}/pm-init.sh
bash ${tmp_fol}/pm-init.sh
```

### Mount /tmp as /output

```sh
tmp_fol=$(mktemp -d)
wget https://raw.githubusercontent.com/SethBodine/audit-tools/main/pm-init.sh -O ${tmp_fol}/pm-init.sh
AUDIT_OUTPUT_DIR="/tmp" bash ${tmp_fol}/pm-init.sh
```


## Saving Results

Most tools support writing output to a file. Direct output to `/output` so it is available outside the container after the session ends.

```sh
# Example - Prowler HTML report
prowler aws -M html -o /output

# Example - trivy JSON report
trivy filesystem . -f json -o /output/trivy-results.json
```

## Browse Documentation

The `wiki` command lets you browse these docs without leaving your shell.

```sh
wiki                    # list all pages
wiki --prowler          # jump to the Prowler page
wiki --search token     # search across all pages
wiki --menu             # interactive arrow-key browser
wiki --update           # pull latest wiki from GitHub
```

## Next Steps

1. Set up cloud credentials - see [Cloud Access and Permissions](Cloud-Access-and-Permissions)
2. Authenticate via CLI - see [Cloud Authentication via CLI](Cloud-Authentication-via-CLI)
3. Run a tool - use `wiki` or the sidebar to navigate to the relevant page
