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
podman image pull ghcr.io/sethbodine/audit-tools                    # update local image with the latest release
podman image purge -f                                               # clean-up anything dangling
container_id=$(podman run -it -p 9194:9194 --rm --detach --name audit-tools ghcr.io/sethbodine/audit-tools /sbin/updatetools)
podman exec -it --user container ${container_id} /bin/bash          # Drop into shell on container
```
# Stop and Clean-up
>Note: By default the container will exit after 48 hours (See updatetools script)
```bash
podman stop ${container_id}
```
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
