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