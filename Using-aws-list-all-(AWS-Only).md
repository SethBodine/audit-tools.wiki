# Prepare the environment
aws-list-all is installed within the base container, no virtual environments are required.

## Updates
aws-list-all is updated at docker image start-up

## Query
### Profile
```
aws-list-all query -p [profile name] -r [Region - e.g. ap-southeast-2] -d [output folder e.g. ./[AWS Account ID/Description]]
```
### Via Environment Variables
```
export AWS_ACCESS_KEY_ID=[Access Key]
export AWS_SECRET_ACCESS_KEY=[Secret]
export AWS_SESSION_TOKEN=[Session Key - MFA or Role required]
aws-list-all query -r [Region - e.g. ap-southeast-2] -d [output folder e.g. ./[AWS Account ID/Description]
```
## Review Data
aws-list-all generates several dozen json files - to view high level information around services in use execute the following command
```
aws-list-all show [output folder e.g. ./[AWS Account ID/Description]/*
```
## Additional Information
- [Github Repo](https://github.com/JohannesEbke/aws_list_all)