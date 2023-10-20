# Using Prowler v3 (AWS and Azure)
Python Virtual Environment has been set up - this contains python requirements 

## Updates
Prowler is updated at container image start-up

## Prepare the environment 
```
cd /opt/prowler3/                 # Execution path
. prowler3.sh                     # activate the venv environment
```
## AWS
### Profile
```
prowler aws -M csv json html -p [profile] -r [region name - usually ap-southeast-2 for Sydney]
```
## Azure
```
prowler azure --az-cli-auth -M csv json html {--subscription-ids [subscription id] ...} # --subscription-ids argument is optional
```
## Additional Information
- [Github Repo](https://github.com/prowler-cloud/prowler)
>Note: the -F argument can be used to name the report file e.g. -F production will create production.* files