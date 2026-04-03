# Using BloodHound

BloodHound maps Active Directory and Azure AD environments to reveal attack paths that would otherwise be invisible. It ingests data collected by SharpHound (on-prem AD) or AzureHound (Azure AD / Entra ID) and lets you run graph queries to find privilege escalation routes and risky relationships.

BloodHound runs in separate containers alongside the main audit-tools container. Two editions are available:

- **BloodHound CE (Community Edition)** - current, actively maintained, recommended
- **BloodHound Legacy** - end of life, documented here for reference only

---

## BloodHound CE

### Install

```sh
cd /opt
mkdir BloodHoundCE && cd BloodHoundCE
wget https://github.com/SpecterOps/BloodHound/raw/main/examples/docker-compose/docker-compose.yml
podman compose -f docker-compose.yml up
```

> Note: Refer to the [BloodHound CE install guide](https://support.bloodhoundenterprise.io/hc/en-us/articles/17468450058267-Install-BloodHound-Community-Edition-with-Docker-Compose) if podman compose has issues with the one-liner installation.

### Access

1. Navigate to [http://localhost:8080](http://localhost:8080)
2. Log in as Admin using the password shown during installation
3. Change the password and record it securely

### Importing Data

1. Click **Administration** in the left menu
2. Under Data Collection, select **File Ingest**
3. Click **Upload File(s)** and select the JSON files produced by AzureHound or SharpHound

> Note: BloodHound CE only accepts JSON files. If the collector produced a ZIP, extract it first.

### Queries

Use the built-in queries from the **Explore** menu. Custom queries are not yet available in CE.

### Reset the Database

```sh
podman volume rm $(podman volume ls -q | grep neo4j-data)
```

---

## BloodHound Legacy

> Note: BloodHound Legacy is end of life and no longer maintained.

### Install

1. Install Kali Linux in a VM
2. Install BloodHound Legacy from the Kali repositories
3. Optionally run [bqm](https://github.com/Acceis/bqm) to generate custom queries

### Running

Launch BloodHound from the Kali start menu.

### Data Import and Custom Queries

TBC

---

## Known Issues

TBC

## Additional Information

### BloodHound CE
- [BloodHound Documentation](https://support.bloodhoundenterprise.io/hc/en-us)
- [Docker Compose README](https://github.com/SpecterOps/BloodHound/blob/main/examples/docker-compose/README.md)

### BloodHound Legacy
- [BloodHound Legacy Docs](https://bloodhound.readthedocs.io/en/latest/)

- [GitHub Repo](https://github.com/SpecterOps/BloodHound)
