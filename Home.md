# Introduction
IDEAS is an application made up of two projects: ideas-studio and ideas-repo. These projects collect all the functionality of editing, file management, users, etc., and they are ready to connect with modules containing different languages.

## Design
IDEAS is designed to be deployed independently to the language modules. Each language module is a standalone web application that provide a REST API that makes use of IDEAS.

# Requirements
1. Java JDK 6 or 7. JRE won’t work. You will need JDK for developing with Maven.Developers.
2. Eclipse for Java EE.
3. Tomcat 7. You can also use XAMPP. It is important to use this version.
4. MySQL. You can use XAMPP.
5. SourceTree.

# Installation
Follow this guide to install IDEAS into your system.

1. Install:
   1.1. Java JDK 6 or 7.
   1.2. MySQL. You can use XAMPP.
   1.3. Tomcat v7. You can also use XAMPP. It is important to use this version.
   1.4. Git: https://git-scm.com/downloads.
   1.5. Maven: https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html.

Configure:
Tomcat server to work under SSL on port 8181. To do that, follow the Quick Start guide as follow: 
https://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html.
IDEAS database:
Create a MySQL database called “ideas” and give privilegies for an username “ideasAdmin” and password “1d3454dm1n”.
database name : ideas.
username : ideasAdmin.
password : 1d3454dm1n.

Import ideas_db_dump.sql into the database created previously.
If you already have a deployable IDEAS .war file, jump down to step 6.2. Otherwise, continue the following steps.
Git clone these projects:
IDEAS-Core: http://clinker.isagroup.es/scm/git/IDEAS-Core (to be change).
IDEAS-Studio: http://clinker.isagroup.es/scm/git/IDEAS-Studio (to be change).
Run:
mvn clean install inside each folder created in the previous step. It is important to run it in the respective order: first IDEAS-Core and then IDEAS-Studio.
Once the previous commands have been executed, you can find IDEASdeployable .war file inside
/path/to/IDEAS-Studio/modules/ideas-app/target/. Rename it to IDEAS.war
Tomcat v7:
for UNIX operating systems, execute the command /path/to/<apache-tomcat-7.x.x>/bin/startup.sh
for Windows, execute \path\to\<apache-tomcat-7.x.x>\bin\startup.bat or use XAMPP graphic tool.
Deploy IDEAS .war file into Tomcat by copying it into 
/path/to/<apache-tomcat-7.x.x>/bin/webapps/ folder.
Access IDEAS deployed application with your browser by going to https://localhost:8181/IDEAS.
## Video tutorial
You can also take a look on these videos for more detailed explanation about _IDEAS_ installation:

* [Part 1/2](https://youtu.be/fX0qiAnmxN4)
* [Part 2/2](https://youtu.be/pFRMX8uwWEM)