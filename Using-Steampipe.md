# Prepare the environment
No prep - steampipe is installed via an install script (it's just easier that way)

## Updates
Steampipe, Modules, and Plugins are updated at docker image start-up

## Modules
All modules can be found in /opt/steampipe-mod-*/. Review the specific documentation for each module for additional information
The following examples will run **ALL** checks and benchmarks - use carefully - and refer to the [documentation](https://steampipe.io/docs/reference/cli/check).
## [AWS](https://hub.steampipe.io/plugins/turbot/aws)
### [AWS Compliance Mod](https://hub.steampipe.io/mods/turbot/aws_compliance)
```
cd /opt/steampipe-mod-aws-compliance
steampipe check all --export csv,html,json,md # CLI Documentation will cover off other file formats
```
#### CIS 1.5 Example (with capturing output to a colour text file)
```
unbuffer steampipe check aws_compliance.benchmark.cis_v150 --export csv,html,json,md | tee steampipe.txt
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
## [AzureAD](https://hub.steampipe.io/plugins/turbot/azuread) & [Azure](https://hub.steampipe.io/plugins/turbot/azure)
### [Azure Compliance Mod](https://hub.steampipe.io/mods/turbot/azure_compliance)
```
cd /opt/steampipe-mod-azure-compliance
steampipe check all --export csv,html,json,md # CLI Documentation will cover off other file formats
```
#### CIS 1.5 Example (with capturing output to a colour text file)
```
unbuffer steampipe check azure_compliance.benchmark.cis_v150 --export csv,html,json,md | tee steampipe.txt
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

## [GCP](https://hub.steampipe.io/plugins/turbot/gcp) & [Google Directory](https://hub.steampipe.io/plugins/turbot/googledirectory)
### [GCP Compliance Mod](https://hub.steampipe.io/mods/turbot/gcp_compliance)
```
cd /opt/steampipe-mod-gcp-compliance
steampipe check all --export csv,html,json,md # CLI Documentation will cover off other file formats
```
#### CIS 1.5 Example (with capturing output to a colour text file)
```
unbuffer steampipe check gcp_compliance.benchmark.cis_v130 --export csv,html,json,md | tee steampipe.txt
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
## [Kubernetes](https://hub.steampipe.io/plugins/turbot/kubernetes)
### [Kubernetes Compliance Mod](https://hub.steampipe.io/mods/turbot/kubernetes_compliance)
```
cd /opt/steampipe-mod-kubernetes-compliance
steampipe dashboard --dashboard-listen network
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