# Prepare the environment
No prep - steampipe is installed via an install script (it's just easier that way)

## Updates
Steampipe, Modules, and Plugins are updated at docker image start-up

## Modules
All modules can be found in /opt/steampipe-mod-*/ Review the specific documentation for each module.
The following examples will run **ALL** checks and benchmarks - use carefully
## [AWS](https://hub.steampipe.io/plugins/turbot/aws)
```
cd /opt/steampipe-mod-aws-compliance
cd /opt/steampipe-mod-aws-insights
cd /opt/steampipe-mod-aws-thrifty
# Run from one of the above folders - review the Documentation on how to specify creds
steampipe check all --export csv,html,json,md
```
## [Azure](https://hub.steampipe.io/plugins/turbot/azuread)
```
cd /opt/steampipe-mod-azure-compliance
cd /opt/steampipe-mod-azure-insights
cd /opt/steampipe-mod-azure-thrifty
# Run from one of the above folders - review the Documentation on how to specify creds
steampipe check all --export csv,html,json,md 
```
## [GCP](https://hub.steampipe.io/plugins/turbot/gcp) and [Google Directory](https://hub.steampipe.io/plugins/turbot/googledirectory)
```
cd /opt/steampipe-mod-gcp-compliance
cd /opt/steampipe-mod-gcp-insights
cd /opt/steampipe-mod-gcp-thrifty
# Run from one of the above folders - review the Documentation on how to specify creds
steampipe check all --export csv,html,json,md 
```
## [Kubernetes](https://hub.steampipe.io/plugins/turbot/kubernetes)
```
cd /opt/steampipe-mod-kubernetes-compliance
cd /opt/steampipe-mod-kubernetes-insights
# TBC
```
## DNS and Web Server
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