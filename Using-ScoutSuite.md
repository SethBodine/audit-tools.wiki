# Prepare the environment
Python Virtual Environment has been set up - this contains python requirements 

## Updates
Scoutsuite is updated at docker image start-up

## Prepare the environment
```
cd /opt/ScoutSuite/                 # Execution path
source venv/bin/activate            # activate the venv environment
pip install --upgrade pip           # Upgrade PIP (if required)
pip install -r requirements.txt     # Install requirements (in the event that this list has changed)
```
## Execute

> Authenticate to Cloud in Question - See Article around Cloud Authentication for additional information
> > python scout.py aws --help
> > python scout.py azure --help
> > python scout.py gcp --help