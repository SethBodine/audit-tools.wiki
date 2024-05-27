# WARNING: SteamPipe Mods are being replaced by [PowerPipe](https://github.com/SethBodine/audit-tools/wiki/Using-Powerpipe)

# Prepare the environment
No prep - steampipe is installed via an install script (it's just easier that way)

## Updates
Steampipe, Modules, and Plugins are updated at container image start-up

## Modules
All modules can be found in /opt/steampipe-mod-*/. Review the specific documentation for each module for additional information
The following examples will run **ALL** checks and benchmarks - use carefully - and refer to the [documentation](https://steampipe.io/docs/reference/cli/check).
## [AWS](https://hub.steampipe.io/plugins/turbot/aws)
### [AWS Compliance Mod](https://hub.steampipe.io/mods/turbot/aws_compliance)
```
cd /opt/steampipe-mod-aws-compliance
steampipe check all --export csv,html,json,md # CLI Documentation will cover off other file formats
```
#### CIS Example (with capturing output to a colour text file)
```
unbuffer steampipe check aws_compliance.benchmark.cis_v300 --export csv,html,json,md | tee steampipe.txt
```
### [AWS Insights Mod](https://hub.steampipe.io/mods/turbot/aws_insights)
```
cd /opt/steampipe-mod-aws-insights
steampipe dashboard --dashboard-listen network
```
[http://localhost:9194](http://localhost:9194)
### [AWS Thrifty Mod](https://hub.steampipe.io/mods/turbot/aws_thrifty)
```
cd /opt/steampipe-mod-aws-thrifty
steampipe dashboard --dashboard-listen network
```
[http://localhost:9194](http://localhost:9194)
### [Terraform AWS Compliance Mod](https://github.com/turbot/steampipe-mod-terraform-aws-compliance)
```
cd /opt/steampipe-mod-terraform-aws-compliance
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
### [AWS Perimeter Mod](https://hub.steampipe.io/mods/turbot/aws_perimeter)
```
cd /opt/steampipe-mod-aws-perimeter
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
### [AWS Top 10 Mod](https://hub.steampipe.io/mods/turbot/aws_perimeter)
```
cd /opt/steampipe-mod-aws-top-10
unbuffer steampipe check aws_top_10.benchmark.account_security --export csv,html,json,md | tee steampipe.txt
```
### [AWS Well-Architected Mod](https://hub.steampipe.io/mods/turbot/aws_well_architected)
```
cd /opt/steampipe-mod-aws-well-architected
unbuffer steampipe check aws_well_architected.benchmark.well_architected_framework --export csv,html,json,md | tee steampipe.txt
```
## [AzureAD](https://hub.steampipe.io/plugins/turbot/azuread) & [Azure](https://hub.steampipe.io/plugins/turbot/azure) & [Microsoft 365](https://hub.steampipe.io/plugins/turbot/microsoft365)
### [Azure Compliance Mod](https://hub.steampipe.io/mods/turbot/azure_compliance)
```
cd /opt/steampipe-mod-azure-compliance
steampipe check all --export csv,html,json,md # CLI Documentation will cover off other file formats
```
#### CIS Example (with capturing output to a colour text file)
```
unbuffer steampipe check azure_compliance.benchmark.cis_v210 --export csv,html,json,md | tee steampipe.txt
```
### [Azure Insights Mod](https://hub.steampipe.io/mods/turbot/azure_insights)
```
cd /opt/steampipe-mod-azure-insights
steampipe dashboard --dashboard-listen network
```
[http://localhost:9194](http://localhost:9194)
### [Azure Thrifty Mod](https://hub.steampipe.io/mods/turbot/azure_thrifty)
```
cd /opt/steampipe-mod-azure-thrifty
steampipe dashboard --dashboard-listen network
```
[http://localhost:9194](http://localhost:9194)
### [Microsoft 365 Compliance Mod](https://hub.steampipe.io/mods/turbot/microsoft365_compliance)
```
cd /opt/steampipe-mod-microsoft365-compliance
unbuffer steampipe check microsoft365_compliance.benchmark.cis_v300 --export csv,html,json,md | tee steampipe.txt
```
### [Terraform Azure Compliance Mod](https://hub.steampipe.io/mods/turbot/terraform_azure_compliance)
```
cd /opt/steampipe-mod-terraform-azure-compliance
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
## [GCP](https://hub.steampipe.io/plugins/turbot/gcp) & [Google Directory](https://hub.steampipe.io/plugins/turbot/googledirectory)
### [GCP Compliance Mod](https://hub.steampipe.io/mods/turbot/gcp_compliance)
```
cd /opt/steampipe-mod-gcp-compliance
steampipe check all --export csv,html,json,md # CLI Documentation will cover off other file formats
```
#### CIS Example (with capturing output to a colour text file)
```
unbuffer steampipe check gcp_compliance.benchmark.cis_v300 --export csv,html,json,md | tee steampipe.txt
```
[http://localhost:9194](http://localhost:9194)
### [GCP Insights Mod](https://hub.steampipe.io/mods/turbot/gcp_insights)
```
cd /opt/steampipe-mod-gcp-insights
steampipe dashboard --dashboard-listen network
```
### [GCP Thrifty Mod](https://hub.steampipe.io/mods/turbot/gcp_thrifty)
```
cd /opt/steampipe-mod-gcp-thrifty
steampipe dashboard --dashboard-listen network
```
[http://localhost:9194](http://localhost:9194)
### [Terraform GCP Compliance Mod](https://hub.steampipe.io/mods/turbot/terraform_gcp_compliance)
```
cd /opt/steampipe-mod-terraform-gcp-compliance
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
## [Kubernetes](https://hub.steampipe.io/plugins/turbot/kubernetes)
### [Kubernetes Compliance Mod](https://hub.steampipe.io/mods/turbot/kubernetes_compliance)
```
cd /opt/steampipe-mod-kubernetes-compliance
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
[http://localhost:9194](http://localhost:9194)
### [Kubernetes Insights Mod](https://hub.steampipe.io/mods/turbot/kubernetes_insights)
```
cd /opt/steampipe-mod-kubernetes-insights
steampipe dashboard --dashboard-listen network
```
[http://localhost:9194](http://localhost:9194)
## [DNS and Web Server](https://hub.steampipe.io/plugins/turbot/net)
```
cd /opt/steampipe-mod-net-insights
steampipe check all --var 'domain_names=["FQDN1", "FQDN2"]' --export csv,html,json,md
```
## [GitHub](https://hub.steampipe.io/plugins/turbot/github)
### [GitHub Compliance](https://hub.steampipe.io/mods/turbot/github_compliance)
```
cd steampipe-mod-github-compliance
unbuffer steampipe check github_compliance.benchmark.cis_supply_chain_v100 --export csv,html,json,md | tee steampipe.txt
```
### [GitHub Sherlock Mod](https://hub.steampipe.io/mods/turbot/github_sherlock)
```
cd /opt/steampipe-mod-github-sherlock
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
## [DigitalOcean](https://hub.steampipe.io/plugins/turbot/digitalocean)
### [DigitalOcean Insights Mod](https://hub.steampipe.io/mods/turbot/digitalocean_insights)
```
cd /opt/steampipe-mod-digitalocean-insights
steampipe dashboard
```
[http://localhost:9194](http://localhost:9194)
## [Snowflake](https://hub.steampipe.io/plugins/turbot/snowflake)
### [Snowflake Compliance](https://hub.steampipe.io/mods/turbot/snowflake_compliance)
```
cd steampipe-mod-snowflake-compliance
unbuffer steampipe check all --export csv,html,json,md | tee steampipe.txt
```
## Report Files
Report files will be generated in the current folder, move these to /output/ to find them on the local machines mapped volume location (by default this is ~/Documents)
## Additional Information
It is recommended you read through the different controls and benchmarks before using steampipe
- [Website](https://steampipe.io)
- [AWS Compliance](https://github.com/turbot/steampipe-mod-aws-compliance)
- [AWS Insights](https://github.com/turbot/steampipe-mod-aws-insights)
- [AWS Spend Insights](https://github.com/turbot/steampipe-mod-aws-thrifty)
- [Azure Compliance](https://github.com/turbot/steampipe-mod-azure-compliance)
- [Azure Insights](https://github.com/turbot/steampipe-mod-azure-insights)
- [Azure Spend Insights](https://github.com/turbot/steampipe-mod-azure-thrifty)
- [GCP Compliance](https://github.com/turbot/steampipe-mod-gcp-compliance)
- [GCP Insights](https://github.com/turbot/steampipe-mod-gcp-insights)
- [GCP Spend Insights](https://github.com/turbot/steampipe-mod-gcp-thrifty)
- [Kubernetes Compliance](https://github.com/turbot/steampipe-mod-kubernetes-compliance)
- [Kubernetes Insights](https://github.com/turbot/steampipe-mod-kubernetes-insights)
- [Domain and Web Server Insights](https://github.com/turbot/steampipe-mod-net-insights)
- [Snowflake Compliance](https://github.com/turbot/steampipe-mod-snowflake-compliance)