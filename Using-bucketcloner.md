# Using bucketcloner (Bitbucket Cloner)
Python Virtual Environment has been set up - this contains python requirements

## Updates
bucketcloner is updated at container image start-up

## Prepare the environment 
```
cd /opt/bucketcloner/            # Execution path
. bb-clone.sh                    # activate the venv environment
```
## List Workspaces
```
buckercloner -u [bitbucket username] -p [app password] workspace
```
## CLone all Repos in BitBucket Workspace
```
buckercloner -u [bitbucket username] -p [app password] -w [workspace] clone
```
## Additional Information
- [Github Repo](https://github.com/prowler-cloud/prowler)
>Note: You will need an Bitbucket App Password configured to use this tool