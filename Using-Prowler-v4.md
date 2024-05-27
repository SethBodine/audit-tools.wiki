# Using Prowler v4 (AWS, Azure, GCP, Kubernetes)
Python Virtual Environment has been set up - this contains python requirements 

## Updates
Prowler is updated when executing `. prowler.sh` venv 

## Prepare the environment 
```
cd /opt/prowler4/                 # Execution path
. prowler4.sh                     # activate the venv environment
```
# Gather Data
## AWS
```
prowler aws -M csv json-asff json-ocsf [profile] -r [region name - usually ap-southeast-2 for Sydney]
```
## Azure
```
prowler azure --az-cli-auth -M csv json-asff json-ocsf {--subscription-ids [subscription id] ...} # --subscription-ids argument is optional
```
## GCP
```
prowler gcp --az-cli-auth -M csv json html {--subscription-ids [subscription id] ...} # --subscription-ids argument is optional
```
## Kubernetes
```
prowler azure --az-cli-auth -M csv json html {--subscription-ids [subscription id] ...} # --subscription-ids argument is optional
```
# Present Data
1. Move output folder into /opt/Prowler4 folder
2. Execute `prowler dashboard`
3. Navigate to [http://localhost:11666](http://localhost:11666)

# Known Issue
If you see `Killed` mid execution the podman container VM does not have enough resources - recreate the VM and add more ram
## Additional Information
- [Github Repo](https://github.com/prowler-cloud/prowler)