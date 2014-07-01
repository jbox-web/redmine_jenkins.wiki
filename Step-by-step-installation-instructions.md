#### Basic install :

* [**(step 1)** Clone the plugin](#wiki-step-1-clone-the-plugin)


#### **(step 1)** Clone the plugin
***

Assuming that you have Redmine installed :

```sh
## Before install the plugin, stop Redmine!

root$ su - redmine
redmine$ cd REDMINE_ROOT/plugins
redmine$ git clone https://github.com/jbox-web/redmine_bootstrap_kit.git
redmine$ git clone https://github.com/jbox-web/redmine_jenkins.git
redmine$ cd redmine_jenkins/
redmine$ cd REDMINE_ROOT
redmine$ bundle install
redmine$ RAILS_ENV=production rake redmine:plugins:migrate

# in case you are running apache2 with passenger, try this:
redmine$   bundle install --deployment

## After install the plugin, start Redmine!

```


I got a problem, when using apache2, passenger and git-gems, like this: http://stackoverflow.com/questions/6648870/is-not-checked-out-bundle-install-does-not-fix-help

```sh
# in case you are running apache2 with passenger, try this:
redmine$ bundle install --deployment
```