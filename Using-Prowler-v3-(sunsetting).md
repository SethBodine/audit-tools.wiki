# Using Prowler v3 (AWS and Azure)
Python Virtual Environment has been set up - this contains python requirements 

## Updates
Prowler is updated at container image start-up

## Prepare the environment 
```
cd /opt/prowler/                 # Execution path
. prowler.sh                     # activate the venv environment
```
## AWS
```
prowler aws -M csv json html -p [profile] -r [region name - usually ap-southeast-2 for Sydney]
```
## Azure
```
prowler azure --az-cli-auth -M csv json html {--subscription-ids [subscription id] ...} # --subscription-ids argument is optional
```
## Known Issue
If you see `Killed` mid execution the podman container VM does not have enough resources - recreate the VM and add more ram
## Additional Information
- [Github Repo](https://github.com/prowler-cloud/prowler)
>Note: the -F argument can be used to name the report file e.g. -F production will create production.* files