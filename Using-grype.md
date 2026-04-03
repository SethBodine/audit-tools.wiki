# Using grype

Grype is a vulnerability scanner for container images and filesystems. It uses the Anchore vulnerability database and supports scanning images from Docker Hub, GHCR, and other registries, as well as local directories, tarballs, and SBOMs.

- Scans container images, filesystems, and SBOMs
- Supports Docker, OCI, and registry-based images
- Integrates with syft for SBOM-driven scanning
- Outputs to table, JSON, CycloneDX, and SARIF

## Prepare the Environment

No setup required. Run from the shell.

## Gather Data

### Container Image

```sh
grype <image-name>:<tag>               # e.g. grype nginx:latest
grype <image-name> --only-fixed        # only show vulnerabilities with available fixes
grype <image-name> --fail-on high      # exit non-zero if HIGH or above found
```

### Filesystem / Local Directory

```sh
grype dir:<path>                       # e.g. grype dir:.
```

### Tarball

```sh
grype docker-archive:<path/to/image.tar>
grype oci-archive:<path/to/image.tar>
```

### SBOM from syft

```sh
syft <image-name> -o json | grype
```

### Filter by Severity

```sh
grype <image-name> --fail-on critical
```

### Output to File

```sh
grype <image-name> -o json > /output/grype-results.json
grype <image-name> -o sarif > /output/grype-results.sarif
grype <image-name> -o cyclonedx-json > /output/grype-sbom.json
```

## Known Issues

- The vulnerability database is downloaded on first run and cached locally. In air-gapped or offline environments the database will be stale — run `grype db update` when network access is available to refresh it.
- Grype matches on package metadata present in the image or filesystem. If a package was installed outside of a package manager (e.g. compiled from source) it will not appear in results.
- False positives can occur where a package name matches a vulnerability entry but the actual code path is not present. Review matches in context before reporting.

## Additional Information

- [GitHub Repo](https://github.com/anchore/grype)
