## Set vars
```bash
cp env.example .env
vi .env
```

## Set webhooks
_See: https://github.com/mxabierto/puppet-webhooks/blob/master/README_GITHUB.md_

Remember to set the hook url to your-endpoint**/event/github**


## Use ruby > 2.0
```bash
rbenv local 2.0.0-p247
bundle install
```

## Setup DB
```bash
bundle exec rake db:migrate
```

## Test
```bash
bundle exec thor projects:list
bundle exec rake spec
```

## Running on heroku
_See: https://github.com/mxabierto/puppet-webhooks/blob/master/HEROKU_QUICKSTART.md_

```bash
✗ curl mxa-hooks.herokuapp.com/events
[]

✗ heroku run thor projects:create mxabierto/ng-ckan BUSCA --jira_labels github needs-review in-progress ready backlog icebox
Running thor projects:create mxabierto/ng-ckan BUSCA --jira_labels github needs-review in-progress ready backlog icebox on mxa-hooks... up, run.9401
Successfully created new project.
ID  Full name          Jira project  Jira labels                                                              Jira components
 1  mxabierto/ng-ckan  BUSCA         ["github", "needs-review", "in-progress", "ready", "backlog", "icebox"]  []

✗ heroku run thor projects:list
Running thor projects:list on mxa-hooks... up, run.3943
ID  Full name          Jira project  Jira labels                                                              Jira components
 1  mxabierto/ng-ckan  BUSCA         ["github", "needs-review", "in-progress", "ready", "backlog", "icebox"]  []
```