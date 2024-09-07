# Heroku
login to [heroku](https://heroku.com)

## PROD vs STAGING environments

## Heroku PostgreSQL
### Database Schema
PostgreSQL database organized into schemas.

Production app reads and writes to PROD. Client data sourced from Citizen Kanine QB account.

Staging app reads and writes to STAGE. Client data sourced from developer sandbox QB acccount.

## Deploy to Heroku with git CLI
confirm git remote:
```
± git remote -v
heroku  https://git.heroku.com/citizen-kanine.git (fetch)
heroku  https://git.heroku.com/citizen-kanine.git (push)
origin  git@github.com:citizenkanineapp/citizenkanineapp.git (fetch)
origin  git@github.com:citizenkanineapp/citizenkanineapp.git (push)
staging https://git.heroku.com/ck-staging.git (fetch)
staging https://git.heroku.com/ck-staging.git (push)
```

```
# push to PROD
git push heroku

# push to STAGE
git push ck-staging
```

*** IMPORTANT ***
npm script heroku-postbuild in [package.json](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/package.json) must be manually edited before pushing to target build environment.

```
  "scripts": {
    "start": "node server/server.js",
    "client": "env-cmd -e development react-scripts start",
    "server": "nodemon --watch server server/server.js",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "build-dev": "env-cmd -e development npm run-script build",
    "build-stage": "env-cmd -e staging npm run-script build",
    "build-prod": "env-cmd -e production npm run-script build",
    "heroku-postbuild": "npm run-script build-prod",
    "eject": "react-scripts eject",
    "clean": "rm -rf node_modules"
  },
```
```
# for DEV
"heroku-post"build": "npm run-script build-dev"
# for STAGE
"heroku-post"build": "npm run-script build-stage"
# for PROD
"heroku-post"build": "npm run-script build-prod"
```

# Quickbooks App

Login to [intuit developer portal](https://developer.intuit.com/)

The 'Citizen Kanine' Intuit App (accessed via app dashboard) allows the production Citizen Kanine App to connect to Intuit Quickbooks API and read and write data to the Citizen Kanine company QB account. For prod app, PROD keys are already stored by heroku. For staging app, DEV keys are already stored by heroku.

The Citizen Kanine Intuit App has a set of both PROD and DEV credentials. PROD credentials give app read and write access to CK QB business account. DEV credentials give app read and write access to developer sandbox QB account. For local development, DEV keys need to be added to .env

No further configuration needed.