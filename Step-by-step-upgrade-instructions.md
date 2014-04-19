```sh
## Before update the plugin, stop Redmine!

root$ su - redmine

redmine$ cd REDMINE_ROOT/plugins/redmine_jenkins
redmine$ git pull
redmine$ git checkout v0.1.0
redmine$ cd REDMINE_ROOT
redmine$ bundle install
redmine$ RAILS_ENV=production rake redmine:plugins:migrate

## After update the plugin, start Redmine!
```