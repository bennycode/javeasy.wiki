- [Hot Deploying Applications](https://access.redhat.com/documentation/en-US/OpenShift/2.0/html/User_Guide/sect-OpenShift-User_Guide-Hot_Deploying_Applications.html)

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
