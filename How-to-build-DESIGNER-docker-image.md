This project gives you the possibility to generate a docker image of DESIGNER governify app. 

**NOTE:** This image will depend on other two docker images: `isagroup/designer-database` 
and `isagroup/designer-modules` when you execute `docker run`. 

You would be interested in [designer-compose repository](https://bitbucket.org/governify/designer-compose), [isagroup/designer-modules](https://bitbucket.org/governify/designer-modules), [isagroup/designer-database](https://bitbucket.org/governify/designer-database)

## BUILD DOCKER IMAGE

You have to consider two file to configure your Designer image:

1. `./designer-config/studio-configuration.json`
2. `./IDEAS.war`

### 1. studio-configuration.json

This file contains the configuration of modules that Designer will use.

```javascript
{
   "workbenchName": "DESIGNER",
   "images": {
       "logo": "designer/appLogoBig.png",
       "search": "designer/Search.png"
   },
   "modules": {
        "ideas-iagree-agreement-language": "/ideas-iagree-agreement-language",
        "ideas-iagree-offer-language": "/ideas-iagree-offer-language",
        "ideas-iagree-template-language": "/ideas-iagree-template-language"
    },
   "configurationFiles": {
       "application": "classpath*:application.properties",
       "security": "classpath*:security.properties",
       "social": "classpath*:social.properties",
       "email": "classpath*:email.properties"
   },
   "helpURI": "https://labs.isa.us.es/IDEAS-help/",
   "googleAnalyticsID": "UA-68297022-1"
}
```
**NOTE:** The endpoint of each module must be "/" + <.war name>.

If you use by default isagroup/designer-modules image, modules you can use are:

1. `ideas-iagree-agreement-language.war`
2. `ideas-iagree-offer-language.war`
3. `ideas-iagree-template-language.war`
4. `ideas-opl-language.war`
5. `ideas-yaml-language.war`
6. `ideas-json-language.war`
7. `ideas-language-angular-controller.war`
8. `ideas-language-angular.war`
9. `ideas-html-language.war`
10. `ideas-plaintext-language.war`

### 2. IDEAS.war

This file MUST be add to the root directory of this project. It is the compiled version of ideas-studio with maven profile of docker-mode of [isa-group/ideas-studio app](https://github.com/isa-group/ideas-studio).

### Build image:

```javascript
docker build -t your_repo/your_image_name:your_tag .
```

## RUN DOCKER CONTAINER

How it's said before, this docker image depends on `isagroup/designer-database` and `isagroup/designer-modules`, first you need run these container and after run designer-studio.

### Basic RUN

This is the simplest way to run this container.

```
#run database
docker run --name=designer-database-container -d -e MYSQL_ROOT_PASSWORD=designer-db isagroup/designer-database

#run designer modules
docker run --name=designer-modules-container -d isagroup/designer-modules

docker run --name=designer-cors-proxy-container -d --link designer-modules-container -e PROXIED_SERVER=https://modules:10943 -e PORT=10980 -e SECURE_PORT=10943 isagroup/cors-proxy

#run designer Studio
docker run --name=designer-studio-container -d -p 80:8080 -p 443:8181 --link designer-database-container:database --link designer-cors-proxy-container:modules isagroup/designer-studio

```

### Shared Repository and Shared database

This way adds some optinal parametres that permit to create two docker volumes. So your documents and database data are shared by all container intances. It means all of your data will always be on your host even you eliminate the containers.

```
#run database
docker run --name=designer-database-container -d -e MYSQL_ROOT_PASSWORD=designer-db -v <your_local_mysql_dir>:/var/lib/mysql isagroup/designer-database

#run designer modules
docker run --name=designer-modules-container -d isagroup/designer-modules

docker run --name=designer-cors-proxy-container -d --link designer-modules-container -e PROXIED_SERVER=https://modules:10943 -e PORT=10980 -e SECURE_PORT=10943 isagroup/cors-proxy

#run designer Studio
docker run --name=designer-studio-container -d -p 80:8080 -p 443:8181 --link designer-database-container:database --link designer-cors-proxy-container:modules -v <your_local_repository_dir>:/usr/local/tomcat/designer-repo isagroup/designer-studio

```

### Use you own SSL configuration

By defaulf, this image uses a selfsign certificate to provide a SSL tomcat configuration. If you add two more volumes to the command you will use your own SSL configuration.

```
#run designer Studio
docker run --name=designer-studio-container -d -p 80:8080 -p 443:8181  --link designer-database-container:database --link designer-cors-proxy-container:modules -v <your_keystore_location>:/usr/local/tomcat/.keystore -v <your_server_xml_location>:/usr/local/tomcat/conf/server.xml isagroup/designer-studio

```

### External access

Also you can add external access to you files repository if you use [isagroup/ideas-repo-bouncer](https://bitbucket.org/governify/ideas-repo-bouncer)

```
#run designer repo bouncer
docker run --name=designer-repo-bouncer-container -d -p 10880:10880 -p 10843:10843 -v <your_local_repository_dir>:/usr/src/app/ideas-repo isagroup/ideas-repo-bouncer

```

**NOTE: ** `<your_local_repository_dir>` must be equal to `<your_local_repository_dir>` on isagroup/designer-studio.