image: registry.bop-advsys-dkr.bopadtree.bop.gov:5443/containers/bop_the_builder:latest

###
# Pipeline stages
###
stages:
  # perform unit tests and package application for deployment
  - test
  # builds docker image for this application
  - build
  # launch branch development/review environment
  - review
  # launch staging environment for integration builds to master
  - staging
  # <manual deployment> quality/assurance qa environment for user acceptance testing
  - qa
  # <manual deployment> deployment to production environment
  - production

###
# Global variables
###
variables:
  ###
  # Secret Variables (See Project Settings/CI-CD)
  ###

  #   - OPENSHIFT_TOKEN - access to kubernetes cluster
  #   - DOCKER_AUTH_CONFIG - access to private registry 
  #   - REVIEW_MYSQL_PASSWORD - access to branch review environment mysql database
  #   - STAGING_MYSQL_PASSWORD - access to staging environment mysql datbase
  #   - QA_MYSQL_PASSWORD - access to qa environment mysql datbase
  #   - PRODUCTION_MYSQL_PASSWORD - access to qa environment mysql datbase

  ###
  # Application/Java VM options
  ###
  
  JAVA_OPTS: "-Xms512m -Xmx1024m -XX:MaxPermSize=256m"

  ###
  # Maven options
  ###
  
  MAVEN_OPTS: "-Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=WARN -Dorg.slf4j.simpleLogger.showDateTime=true -Djava.awt.headless=true"
  MAVEN_CLI_OPTS: "--batch-mode --errors --fail-at-end --show-version -DinstallAtEnd=true -DdeployAtEnd=true -Dmaven.wagon.http.ssl.insecure=true -Dmaven.wagon.http.ssl.allowall=true -Dmaven.wagon.http.ssl.ignore.validity.dates=true -Dlocal.dbload.skip=true"

  ###
  # Openshift/Kubernetes cluster info
  ###
  
  OPENSHIFT_SERVER: https://bop-advsys-dkr.bopadtree.bop.gov:8443
  OPENSHIFT_DOMAIN: bop-advsys-dkr.bopadtree.bop.gov
  
  # need to resolve git ssl verification resolution on bop_the_builder image
  GIT_SSL_NO_VERIFY: "false"
  
  ###
  # DATASOURCE OPTIONS
  ###

  # DATABASE_TYPE valid options: none, mysql  
  DATABASE_TYPE: mysql
  MYSQL_IMAGE: "${CI_REGISTRY}/containers/mysql:latest"
  MYSQL_SCHEMA: "datasource"
  MYSQL_USER: "root"
  DATA_INIT_FILE: "src/test/resources/data/schema.sql"
  
  ###
  # Service Ingress Options
  ###
  
  # Ingress protocols valid options: http, https
  INGRESS_PROTOCOL: "https"
  
  # SSL Types: none, passthough, edge
  SSL_TYPE: "passthough"
  SVC_TARGET_PORT: "8443"
  
  # Path to a CA certificate file.
  # SSL_EDGE_CA_CERT: ca.crt
  
  # Path to a certificate file.
  # SSL_CERT: svc.crt
  
  # Path to a key file
  # SSL_KEY: key.crt
  
###
# Cache downloaded dependencies and plugins between builds.
# ... and build target
###
cache:
  paths:
    - /root/.m2/repository/
    - ./target

###
# Test environment/tasks configuration
###
test:
  variables:
    MYSQL_HOSTNAME: "registry.bop-advsys-dkr.bopadtree.bop.gov__containers__mysql"
    MYSQL_DATABASE: "$MYSQL_SCHEMA"
    MYSQL_ROOT_PASSWORD: "$REVIEW_MYSQL_PASSWORD"

  stage: test

  before_script:
    # preload test database with schema.sql
    - "if [ $DATABASE_TYPE == mysql && -f $DATA_INIT_FILE ]; then mysql -h $MYSQL_HOSTNAME -P 3306 -u root -p$MYSQL_ROOT_PASSWORD $MYSQL_DATABASE < $DATA_INIT_FILE; fi"

  script:
    # run tests    
    - "mvn $MAVEN_CLI_OPTS test package"
    
  # services tests depend on
  services:
    - "$MYSQL_IMAGE"

###
# Build container image for this repo
###
build:
  script:
    # generate docker image and add to registry
    - export IMAGE_TAG=$(echo -en $CI_BUILD_REF_NAME | tr -c '[:alnum:]_.-' '-')
    - docker login -u "gitlab-ci-token" -p "$CI_BUILD_TOKEN" $CI_REGISTRY
    - docker build --pull -t "$CI_REGISTRY_IMAGE:$IMAGE_TAG" .
    - docker push "$CI_REGISTRY_IMAGE:$IMAGE_TAG"
    
###    
# deployment script referenced from all phases beyond build.
###
.deploy: &deploy
  before_script:
    # sanitize app name
    - "APP=${APP,,}"
    - "APP=${APP:0:24}"
    - "APP_DB=${APP}-mysql"
    
    # log into openshift and create project if it doesn't exist
    - "oc login $OPENSHIFT_SERVER --token=$OPENSHIFT_TOKEN --insecure-skip-tls-verify"
    - "oc project ${CI_PROJECT_NAME,,} 2> /dev/null || oc new-project ${CI_PROJECT_NAME,,}"
    
    # add gitlab-dockercfg secret and assign to service accounts
    - "oc get secret gitlab-dockercfg 2> /dev/null || oc secrets new-dockercfg gitlab-dockercfg --docker-server=registry.bop-advsys-dkr.bopadtree.bop.gov:5443 --docker-username=$DEPLOYMENT_USER --docker-password=$DEPLOYMENT_PASSWORD --docker-email=someuser@bop.gov"
    - "oc secrets add serviceaccount/default secrets/gitlab-dockercfg --for=pull"
    - "oc secrets add serviceaccount/builder secrets/gitlab-dockercfg"
    - "oc secrets add serviceaccount/deployer secrets/gitlab-dockercfg"
    
  script:
    # images to use for deployment
    - "IMAGE_TAG=$(echo -en $CI_BUILD_REF_NAME | tr -c '[:alnum:]_.-' '-')"
    - "MYSQL_IMAGE=${CI_REGISTRY}/containers/mysql:latest"
    - "APP_IMAGE=${CI_REGISTRY}/bop-gov/newsapp:$IMAGE_TAG"
    
    # determine if services already exist
    - "set +o pipefail"
    - "SVC_DB_MISSING=true"
    - "SVC_APP_MISSING=true"
    - "oc get services $APP_DB 2>&1 | grep 'No resources found' || SVC_DB_MISSING=false"
    - "oc get services $APP 2>&1 | grep 'No resources found' || SVC_APP_MISSING=false"
    
    # determine if route already exists
    - "SVC_ROUTE_MISSING=true"
    - "oc get route $APP 2>&1 | grep 'No resources found' || SVC_APP_MISSING=false"
    - "set -o pipefail"
    
    # create database service if not present else rollout update then sleep for 15 seconds to give time for db startup.
    - "if [ $SVC_DB_MISSING == true && $DATABASE_TYPE == mysql ]; then oc new-app --insecure-registry --name=$APP_DB -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD -e MYSQL_DATABASE=$MYSQL_DATABASE --docker-image=$MYSQL_IMAGE; else if [ $SVC_DB_MISSING == false && $DATABASE_TYPE == mysql ]; then oc rollout latest $APP_DB; fi"
    - "if [ $DATABASE_TYPE == mysql ]; then sleep 15; fi"

    # create application service if not present else rollout update
    - "if $SVC_APP_MISSING == true; then oc new-app --insecure-registry --name=$APP --docker-image=$APP_IMAGE; else oc rollout latest $APP; fi"

    # determine if route needs to be (re)created
    # - "SVC_CREATE_ROUTE_FLAG=$SVC_ROUTE_MISSING"
    # - "if $SVC_ROUTE_MISSING == false; then EXISTING_ROUTE_TYPE=oc get route staging | grep $APP | awk '{print $5}'; fi"
    # - "if [ $SSL_TYPE == 'none' ]; then oc expose service $APP --hostname=${APP_HOST,,}; elif [ $SSL_TYPE == 'passthrough' ]; then oc create route passthrough $APP --service $APP --hostname=${APP_HOST,,} --port=$SVC_TARGET_PORT; fi"
    
    # retrieve database host
    - MYSQL_HOSTNAME=`oc get services | grep "${APP}-mysql" | awk '{print $2}'`
    # set database parameters via JAVA_OPTS
    - "oc set env dc/$APP JAVA_OPTS=\"$JAVA_OPTS -Dmysql.hostname=$MYSQL_HOSTNAME -Dmysql.database=$MYSQL_DATABASE -Dmysql.root.password=$MYSQL_ROOT_PASSWORD\""
    
    # if using DB, preload database instance with schema.sql
    - "if [ $DATABASE_TYPE == mysql && -f $DATA_INIT_FILE ]; then mysql -h $MYSQL_HOSTNAME -P 3306 -u root -p$MYSQL_ROOT_PASSWORD $MYSQL_DATABASE < $DATA_INIT_FILE; fi"
    
    
###
# Review Environment configuration
###
review:
  variables:
    APP: $CI_PROJECT_NAME-$CI_BUILD_REF_NAME
    APP_HOST: $CI_PROJECT_NAME-$CI_BUILD_REF_NAME.$OPENSHIFT_DOMAIN
    MYSQL_DATABASE: "$MYSQL_SCHEMA"
    MYSQL_ROOT_PASSWORD: "$REVIEW_MYSQL_PASSWORD"
    GIT_SSL_NO_VERIFY: "true"
  <<: *deploy
  stage: review
  environment:
    name: review/$CI_BUILD_REF_NAME
    url: "${INGRESS_PROTOCOL}://$CI_PROJECT_NAME-$CI_BUILD_REF_NAME.$OPENSHIFT_DOMAIN"
    on_stop: stop-review
  only:
    - branches
  except:
    - master

###
# stop-review script
###
stop-review:
  <<: *deploy
  stage: review
  script:
    # sanitize app name
    - "APP=${APP,,}"
    - "APP=${APP:0:24}"
    - oc delete all -l "app=$APP"
    - oc delete all -l "app=${APP}-mysql"
  when: manual
  variables:
    APP: $CI_PROJECT_NAME-$CI_BUILD_REF_NAME
    GIT_STRATEGY: none
  environment:
    name: review/$CI_BUILD_REF_NAME
    action: stop
  only:
    - branches
  except:
    - master

###
# Staging Environment configuration
###
staging:
  variables:
    APP: staging
    APP_HOST: $CI_PROJECT_NAME-staging.$OPENSHIFT_DOMAIN
    MYSQL_DATABASE: "$MYSQL_SCHEMA"
    MYSQL_ROOT_PASSWORD: "$STAGING_MYSQL_PASSWORD"
    GIT_SSL_NO_VERIFY: "true"
  <<: *deploy
  stage: staging
  environment:
    name: staging
    url: "${INGRESS_PROTOCOL}://$CI_PROJECT_NAME-staging.$OPENSHIFT_DOMAIN"
  only:
    - master

###
# QA Environment configuration
###
qa:
  variables:
    APP: qa
    APP_HOST: $CI_PROJECT_NAME.$OPENSHIFT_DOMAIN
    MYSQL_DATABASE: "$MYSQL_SCHEMA"
    MYSQL_ROOT_PASSWORD: "$QA_MYSQL_PASSWORD"
    GIT_SSL_NO_VERIFY: "true"
  <<: *deploy
  stage: qa
  when: manual
  environment:
    name: qa
    url: "${INGRESS_PROTOCOL}://$CI_PROJECT_NAME.$OPENSHIFT_DOMAIN"
  only:
    - master
    
    
###
# Production Environment configuration
###
Production:
  variables:
    APP: qa
    APP_HOST: $CI_PROJECT_NAME.$OPENSHIFT_DOMAIN
    MYSQL_DATABASE: "$MYSQL_SCHEMA"
    MYSQL_ROOT_PASSWORD: "$QA_MYSQL_PASSWORD"
    GIT_SSL_NO_VERIFY: "true"
  <<: *deploy
  stage: production
  when: manual
  environment:
    name: production
    url: http://$CI_PROJECT_NAME.$OPENSHIFT_DOMAIN
  only:
    - master