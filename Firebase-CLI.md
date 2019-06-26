Some useful Firebase commands that can be run from the `farmsmart-firebase` root directory

Project

```bash
# view all projects you are allowed to access
firebase list

# point to a project
firebase use <project_id>
```

Functions

```bash
# add config
firebase functions:config:set <key>="<value>" <key>="<value>"

# retrieve all cloud function configs set for the current project
firebase functions:config:get

# deploy all cloud functions in the project
firebase deploy --only functions

# deploy a specific cloud function
firebase deploy --only functions:<name_of_cloud_function>

# delete cloud functions if deleted form index.js
firebase functions:delete <name_of_cloud_function> --region us-central1 --force
```

Deployment

```bash
# full deploy of all services and rules
firebase deploy

# deploy an individual service
firebase deploy --only <service>
```
