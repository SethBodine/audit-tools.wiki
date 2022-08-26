# Using Prowler
Python Virtual Environment has been set up - this contains python requirements 

## Updates
Prowler is updated at docker image start-up

## Prepare the environment
```
cd /opt/Prowler/                 # Execution path
. prowler.sh                     # activate the venv environment
```
### Leverage Screen
Use [Screen](https://github.com/SethBodine/docker/wiki/Using-screen) to run multiple prowler sessions
## AWS
### Profile
```
./prowler -M csv,json,html -p [profile] -r [region name - usually ap-southeast-2 for Sydney]
```
### Assuming a Role
```
./prowler -M csv,json,html -p [profile] -r [region name - usually ap-southeast-2 for Sydney] -A [AWS Account] -R [IAM Role Name]
```
## Additional Information
- [Github Repo](https://github.com/prowler-cloud/prowler)