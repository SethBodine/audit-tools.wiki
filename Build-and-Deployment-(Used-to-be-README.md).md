# Environment Prep
## New Build (aka Podman)
### [Podman Install](https://podman.io/getting-started/installation) - Alternative to Docker and recommended for MACOS
MACOS build notes
```bash
xcode-select --install                                                                                           # Required
brew install podman                                                                                              # brew to the rescue
podman machine init --now --cpus=4 --memory=4096 --timezone $(curl https://ipapi.co/timezone) --disk-size 50     # all args are optional.
podman machine start                                                                                             # only use if --now wasn't used - podman deploys a VM that contains the containers... security through virtualisation???
```
> Note: Drive Mapping is not supported so `podman cp` is used to transfer files and folders
## Legacy Build (aka via Docker)
### Docker Install Engine
Ensure you review the docker installation - [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/) Licensing has changed recently.
- [Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
- [Debian](https://docs.docker.com/engine/install/debian/#install-using-the-repository)
- [RHEL](https://docs.docker.com/engine/install/rhel/#install-using-the-repository)
- [Fedora](https://docs.docker.com/engine/install/fedora/#install-using-the-repository)
> Note: from this point forward, all instructions are interchangeable podman <-> docker unless otherwise specified.
# Environment Prep
The following commands will clean-up and build this repo from github. Please note some documentation has changed, so before updating things, execute the following clean-up command.
```bash
podman system prune -a -f --filter "label=audit-tools"              # use this to clean-up stale container images
```
# (New) Launch Container from Github [Package](https://github.com/SethBodine/docker/pkgs/container/audit-tools)
```bash
podman machine ssh sudo date --set $(date +'%Y-%m-%dT%H:%M:%S')     # temporary fix for known issue https://github.com/containers/podman/issues/11541
container_id=$(podman run -it -p 9194:9194 --tz=$(curl https://ipapi.co/timezone) --rm --detach --name audit-tools ghcr.io/sethbodine/audit-tools:main /sbin/updatetools)
podman exec -it --user container ${container_id} /bin/bash            # Drop into shell on container
```
> Note: if you are using docker, you can mount a local volume by adding ` -v ~/Documents:/output ` into the arguments after ` -p 9194:9194 `

# (Old) Build Container - ideal for slow network speeds, or you enjoy watching paint dry. 
```bash
podman system prune -a -f --filter "label=audit-tools"
podman build github.com/SethBodine/docker#main -t audit-tools --label audit-tools                            # time to build ~10-15mins
container_id=$(podman run -it -p 9194:9194 --rm --detach --name audit-tools audit-tools /sbin/updatetools)
podman exec -it --user container ${container_id} /bin/bash            # Drop into shell on container
```
# Stop and Clean-up
>Note: By default the container will exit after 48 hours (See updatetools script)
```bash
podman stop ${container_id}
```
## Tools and How to use
Everything is deployed under /opt, further reading can be found for tools at these lcoations
* [ScoutSuite](https://github.com/nccgroup/ScoutSuite/) -  an open source multi-cloud security-auditing tool
* [Steampipe](https://steampipe.io/) - an open source tool for querying cloud APIs in a universal way and reasoning about the data in SQL
* [Prowler v2 and v3](https://github.com/prowler-cloud/prowler) - Perform AWS and Azure security best practices assessments, audits, incident response, continuous monitoring, hardening and forensics readiness
* [Kubeaudit](https://github.com/Shopify/kubeaudit) - Audit Kubernetes clusters against common security controls 
* [Trufflehog](https://github.com/trufflesecurity/trufflehog) - Find and verify credentials 
* [testssl.sh](https://github.com/drwetter/testssl.sh) - Testing TLS/SSL encryption anywhere on any port
### Other Tools
- Perl
- Python3
- golang
- nmap
- ping
- dig
- whois
### CLIs - login and update credentials before using the tools
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/) - Azure command-line interface (Azure CLI) is a set of commands used to create and manage Azure resources
* [AWS CLI](https://aws.amazon.com/cli/) - The AWS Command Line Interface (AWS CLI) is a unified tool to manage your AWS services
* [GCP CLI](https://cloud.google.com/sdk/gcloud/) - The Google Cloud CLI is a set of tools to create and manage Google Cloud resources
### Output Location [https://docs.podman.io/en/latest/markdown/podman-cp.1.html](podman)
* Move/copy any files to transfer externally to /output
```
podman cp ${container_id}:/output ~/Documents
```
### Update Tool
Execute the following command to update the tools in the container, however, at container launch this will execute - and stay running (sleep) to stop the container just closing.
```bash
/sbin/updatetools
```
