# Using Prowler v4 (AWS, Azure, GCP, Kubernetes)
Python Virtual Environment has been set up - this contains python requirements 

## Updates
Prowler is updated when executing `. prowler4.sh` venv 

## Prepare the environment 
```
cd /opt/prowler4/                 # Execution path
. prowler4.sh                     # activate the venv environment
```
# Gather Data
## AWS
```
prowler aws -M csv json-asff json-ocsf --profile [profile] -r [region name - usually ap-southeast-2 for Sydney]
```
## Azure
```
prowler azure --az-cli-auth -M csv json-asff json-ocsf {--subscription-ids [subscription id] ...} # --subscription-ids argument is optional
```
## GCP
```
prowler gcp  -M csv json-asff json-ocsf 
```
## Kubernetes
```
prowler kubernetes -M csv json-asff json-ocsf 
```
# Present Data
1. Move appropriate output folder into /opt/prowler4 folder
```
# From Host
podman cp [folder] audit-tools:/opt/prowler4/
# In Container
cd /opt/prowler4
mv [folder] output
```
2. Execute `HOST=0.0.0.0 prowler dashboard`
3. Navigate to [http://localhost:11666](http://localhost:11666) and browse data

# Known Issue
If you see `Killed` mid execution the podman container VM does not have enough resources - recreate the VM and add more ram
## Additional Information
- [Github Repo](https://github.com/prowler-cloud/prowler)