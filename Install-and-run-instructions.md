# Backend

## Prerequisites

MongoDB (3.4) and Python (3.6.x) should be installed prior to Agilego backend installation

Run mongo and create agilego user

>    mongo --port 27017

>    use admin

>    db.createUser(

>    {

>         user: "agilego",

>         pwd: "1",

>         roles: [ { role: "root", db: "admin" } ]

>    }

>    )

## Installation

pip install agilego

## Configuration

You need to [configure](https://github.com/yero13/agilego.be/tree/master/agilego/cfg)
* sprint id, project, Jira URL in /cfg/env.json for PROD environment
* databases in /cfg/db.json and run - set host:port, user/password for 'jira-import', 'scrum-transform', 'scrum-api', 'jira-export' databases

## Running

### Scope import

Run 
* import_scope.py --login=<jira_login> --pswd=<jira_password> --target=scope
* transform.py --target=scope
 
Target is _scope_ or _actual_ for scope and actual status import correspondingly.

Please note
* sprint should be active and have start/end dates defined
* Jira issues time tracking should be enabled 
* it is configured to work with default Jira task types and statuses. 

If you have custom Jira configuration Agilego configuration files [jira-sprint-backlog-request.json](https://github.com/yero13/agilego.be/blob/master/agilego/cfg/jira/jira-sprint-backlog-request.json) and [scrum-import-transform.json](https://github.com/yero13/agilego.be/blob/master/agilego/cfg/scrum/scrum-import-transform.json) should be changed correspondingly

### Jira export

Currently Agilego exports resource allocation information <GROUP>_<ALLOCATION_DATE> in Jira custom field. Correspondingly, field Labels type should be configured in Jira and its id should be defined in /cfg/env.json 

Then run export.py --login=<jira_login> --pswd=<jira_password> 

### API

Run FLASK_APP=api.py flask run (Linux) or api.bat (Windows)

# Frontend

Node.js should be installed prior to Agilego backend installation

## Installation

* git clone -b 0.2.0 https://github.com/yero13/agilego.fe (or another stable branch)
* npm install

## Configuration

Please set backend apiUrl in [environment.ts](https://github.com/yero13/agilego.fe/blob/master/src/environments/environment.ts)

## Running

npm start