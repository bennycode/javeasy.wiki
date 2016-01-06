- [Hot Deploying Applications](https://access.redhat.com/documentation/en-US/OpenShift/2.0/html/User_Guide/sect-OpenShift-User_Guide-Hot_Deploying_Applications.html)
- http://stackoverflow.com/questions/12657168/can-i-use-my-existing-git-repo-with-openshift

## Running on OpenShift

Create an account at https://www.openshift.com

Create a jbossas application

    rhc app create kitchensinkhtml5 jbossas-7

Add this upstream kitchensink-html5-mobile repo

    cd kitchensinkhtml5
    git remote add upstream -m master git://github.com/openshift-quickstart/kitchensink-html5-mobile-example.git
    git pull -s recursive -X theirs upstream master

Then push the repo upstream

    git push

That's it, you can now checkout your application at:

    http://kitchensinkhtml5-$namespace.rhcloud.com

## Travis setup

**Commands**

```bash
travis login
travis setup openshift -r welovecoding/javeasy

OpenShift user: openshift@welovecoding.com
OpenShift password: ******************************
OpenShift application name: javeasy 
OpenShift domain: welovecoding
Deploy only from welovecoding/javeasy? yes
Encrypt Password? yes
```

**.travis.yml**

```yml
# http://docs.travis-ci.com/user/deployment/openshift/
deploy:
  provider: openshift
  user: openshift@welovecoding.com
  password:
    secure: H...
  app: javeasy
  domain: welovecoding
  on: master
```

## Action Hooks

For information about action hooks supported by OpenShift, consult the documentation:

- http://docs.openshift.org/origin-m4/oo_user_guide.html#action-hooks
- https://developers.openshift.com/en/managing-action-hooks.html
- https://developers.openshift.com/en/managing-modifying-applications.html

Finding action hooks on gear:

```bash
rhc ssh jbosswildfly
cd $OPENSHIFT_REPO_DIR/.openshift/action_hooks
```
