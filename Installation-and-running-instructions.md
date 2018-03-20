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
* sprint, project, Jira URL in env.json
* databases in db.json and run

## Running

### Scope import

