# Contributing to Application Security Reference Examples
Please remember to add any new third party libraries to [license-3rdparty.csv](LICENSE-3rdparty.csv)

## Setup
1. Create a new file named docker-compose.<attackname>.yaml
    - Copy the agent and vulnerable website services from an existing docker-compose file to the new file
    - (optional) copy the set_up website service if the attack needs additional accounts already created
2. Create a new folder with the attack name
3. Within that folder, create a Dockerfile and README.md 
    - If creating your own attack script, add it in this folder
4. Update the [README.md](README.md) with the new attack
    - the attack list at the top
    - the run attack commands in step 4

## Running the app locally 

With the Datadog agent
``` 
ddtrace-run python apps.py 
```

Without the  agent
```
 python apps.py
 ```

## Updating the base application

This application is nothing fancy. Everything is housed in the [website folder](/website/). 
To add a new webpage
- create a new python file
- In [__init__.py](website/__init__.py),
    - add ```from .<page_name> import <page_name>``` on line 19ish
    - add ```app.register_blueprint(<page_name>, url_prefix='/')``` on line 22ish
- Create <page_name>.html in [templates](website/templates/)
- Any database can be create in [models.py](website/models.py)
