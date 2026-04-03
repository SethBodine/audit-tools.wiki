# Using trivy

Trivy is a comprehensive vulnerability and misconfiguration scanner. It covers container images, filesystems, Git repositories, Kubernetes clusters, and infrastructure as code. It detects OS package vulnerabilities, application dependency issues, exposed secrets, and IaC misconfigurations.

- Scans container images, filesystems, repos, Kubernetes, and IaC
- Detects CVEs, misconfigurations, exposed secrets, and license issues
- Supports Terraform, CloudFormation, Kubernetes, Helm, Dockerfile
- Outputs to table, JSON, SARIF, CycloneDX, and SPDX

## Prepare the Environment

No setup required. Run from the shell.

## Gather Data

### Container Image

```sh
trivy image <image-name>:<tag>         # e.g. trivy image nginx:latest
trivy image --severity HIGH,CRITICAL <image-name>
trivy image -f json -o /output/trivy-image.json <image-name>
```

### Filesystem

```sh
trivy filesystem <path>                # e.g. trivy filesystem .
trivy filesystem --scanners vuln,secret <path>
```

### Git Repository

```sh
trivy repo <repo-url>                  # e.g. trivy repo https://github.com/org/repo
trivy repo .                           # scan current directory as a repo
```

### IaC and Misconfiguration Scanning

```sh
trivy config <path>                    # scan IaC files for misconfigurations
trivy config --severity HIGH,CRITICAL <path>
```

### Terraform

```sh
trivy config <terraform-directory>
```

### Kubernetes Manifests

```sh
trivy config <k8s-manifests-directory>
trivy filesystem <k8s-manifests-directory>
```

### Kubernetes Cluster (live)

```sh
trivy k8s --report summary cluster
trivy k8s --report all cluster
```

### Secret Scanning

```sh
trivy filesystem --scanners secret <path>
trivy image --scanners secret <image-name>
```

### Generate SBOM

```sh
trivy image --format cyclonedx <image-name> > /output/sbom.json
```

## Known Issues

TBC

## Additional Information

- [GitHub Repo](https://github.com/aquasecurity/trivy)
