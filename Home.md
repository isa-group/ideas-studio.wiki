# Introduction
IDEAS is a Java application environment made up of three projects: 

*  ideas-studio : https://github.com/isa-group/ideas-studio.git
*  ideas-base-module : https://github.com/isa-group/ideas-base-module.git
*  ideas-repo : https://github.com/isa-group/ideas-repo.git

These projects collect all the functionality of file management, users, etc., and they are ready to connect with modules containing different languages.

## Design
IDEAS is designed to be deployed independently to the language modules. Each language module is a standalone web application that provide a REST API that makes use of IDEAS.

# Requirements
1. [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) JDK 6 or 7. JRE won’t work. You will need JDK for developing with Maven.Developers.
2. [Eclipse](http://www.eclipse.org/downloads/) for Java EE.
3. Tomcat 7 (**don't** use a higher or lower version). You can also use [XAMPP](https://www.apachefriends.org/es/download.html) if you are using Windows.
4. MySQL. You can use [XAMPP](https://www.apachefriends.org/es/download.html).
5. [SourceTree](https://www.sourcetreeapp.com/).

# Installation
Follow this guide to setup IDEAS environment in your system.

1.  **Git and Sourcetree**:

   The first thing you have to do is to install [Sourcetree](https://www.sourcetreeapp.com/). It's an easy and intuitive way to work with git repositories. Clone [ideas-studio](https://github.com/isa-group/ideas-studio.git) and [ideas-repo](https://github.com/isa-group/ideas-repo.git) repositories. In this step, [ideas-base-module](https://github.com/isa-group/ideas-base-module.git) is not required, because is only used to deploy modules.

    Checkout the **master** and **develop** branches. If you have any questions, check the guide [Sourcetree](https://www.sourcetreeapp.com/) available in section guides.

2.  **Java**:

    A version of the JDK (JRE is **not valid**) is required. If you don't have it yet, can [download](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and install it.
    
    To set the use JDK instead of JRE in Eclipse:

    1.  Go to Eclipse preferences
    2.  In the left panel: `Java> Installed JREs`
    3.  Add JDK using the installation directory
    4. Make sure that you have checked JDK and **uncheck** JREs.

3.  **Eclipse**:

    1.  Once we have all the necessary products, we proceed to import it into Eclipse. Install Eclipse for Java EE Developers version. It will save a lot of time. At least it would be necessary to have a maven plugin for Eclipse, eg: m2e - Maven Eclipse Integration.
    2.  Import projects: 
        `Import > Maven > Maven Existing Projects`
    3.  When you import each project conducted a mvn install:
        Right click on the `Project > Run As > Maven install`

4.  **Tomcat and MySQL**:

    We will need to install a MySQL server so a simple option would be to install XAMPP that comes with Tomcat v7. You can also install Tomcat separately.

    You need to configure the server to work under **SSL** on port 8181, because IDEAS uses https protocol. To do this, follow the "Quick Start" guide as follows: https://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html

    **Note**: Important: Avoid having to configure more advanced settings and use the password "changeit" for both the certificate and keys store.

5. **Database configuration**:

    1.  Create a database with the example name "ideas" or any other you want, and give it a user account privilege, in our example we will use "ideasAdmin" and "1d3454dm1n". ideas-studio is configured by default with these example values.

    2.  If you need, change the database settings by changing the database parameters specified by `ideas-studio > pom.xml` using properties:

   ```xml
   <application.mysqlDB>ideas</application.mysqlDB>
   <application.mysqlUser>ideasAdmin</application.mysqlUser>
   <application.mysqlPass>1d3454dm1n</application.mysqlPass>
   ```

    If you doesn't want to specify these values like a `pom.xml` properties, you can also customize these values in: `ideas-studio > src > main > webapp > WEB-INF > config > data.xml`

    ```xml
    <bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource" destroy-method="close">
        <property name="driverClass" value="com.mysql.jdbc.Driver" />
        <property name="jdbcUrl" value="jdbc:mysql://localhost:3306/${application.mysqlDB}" />
        <property name="user" value="${application.mysqlUser}" />
        <property name="password" value="${application.mysqlPass}" />
    </bean>
    ```

    3. Create the database user with his respectively password, and give him privilege to access and modify the database.

    4. Create ideas database basic schema by importing [ideas_db_dump.sql](http://clinker.isagroup.es/redmine/attachments/download/27/ideas_db_dump.sql).

6.  **Deploy**:

    To deploy the application, you need to:

    1.  Create a Tomcat server on Eclipse, if it is the first time, you will need to reference Tomcat installation path.

    2.  Add the required projects you have cloned to Tomcat server:
        * ideas-studio
        * ideas-repo

    3.  We recommend you to configure your **PermGen**:

        1.  In Eclipse, go to `Run > Run Configurations`
        2.  Select Tomcat server.

        3.  Open "Arguments" tab and add into "VM arguments":

            `-Xms512m -Xmx1024m -XX:MaxPermSize=256m`

        4.  Press "Apply".

        At this point, you are ready to run Tomcat server, and deploy ideas-studio and ideas-repo.

    4.  Press "Start the server".

    5.  Once the server was successfully deployed, access `https://localhost:8181/IDEAS` to view the application workbench.

## Video tutorial
You can also take a look on these videos for more detailed explanation about IDEAS installation:

* [Part 1/2](https://youtu.be/fX0qiAnmxN4)
* [Part 2/2](https://youtu.be/pFRMX8uwWEM)

# Configuration

## Database

The expected configuration for the database is specified in the `ideas-studio > src > main > resources > META-INF > persistence.xml`. The first time you execute IDEAS you can uncomment generation lines to create the tables in the database, or import the [ideas_db_dump.sql](http://clinker.isagroup.es/redmine/attachments/download/27/ideas_db_dump.sql) into the database.

## Language module

To configure the application with a module:

1.  Open the studio configuration file `ideas-studio > src > main > webapp > WEB-INF > config > studio-configuration.json`.

    **Note:** if you are contributing on this project you should **never** modify the "studio-configuration.json" file. Instead of that, you must **create** a "develop-configuration.json" on the same path and with the same structure of the studio configuration file. The "studio-configuration.json" should be only modified by a release manager. For more information, please, check the [Development Policy](https://github.com/isa-group/ideas-studio/wiki/Development-Policy) section.

2.  Add a new line with the key value pair "id: uri" into "languages", indicating the module configuration values. For example, if you want to deploy the iAgree Template Language module, add the lines below:

    ```json
    {
        languages: {
            "iagree-template-language": "/ideas-iagree-template-language"
        }
    }
    ```

    If you don't know which "id: uri" to add, you can find these values in `"ideas-module-name" > src > main > webapp > WEB-INF > classes > language_manifest.json`. The "uri" value correspond to the name of the generated language module `.war` file.

## Login Social

You can find the necessary information to authenticate with Facebook, Twitter and Google in the `ideas-studio > src > main > resources > social.properties` file. They are configured to work with IDEAS APIs by default.

If you want to set up a social login for a new application, you will need to create social profiles in these three social applications and modify the `consumerKey` and `consumerSecret`.

## Confirmation Email

To register user into IDEAS using register form (without social login), an confirmation email will be sent to the user.

To customize the e-mail messages, modify `ideas-studio > src > main > resources > email.properties`.

You can also customize the configuration base url link sent by email modifying the **pom.xml** properties below:

```xml
<mail.link.baseURI>https://labs.isa.us.es</mail.link.baseURI>
<mail.link.port>8181</mail.link.port>
<mail.link.app>IDEAS</mail.link.app>
```

or by changing these values directly into the Spring bean in :

```xml
<bean class="es.us.isa.ideas.app.mail.ConstantCustomizer">
    <property name="key" value="$confirmationUrl"/>
    <property name="value" value="${mail.link.baseURI}:${mail.link.port}/${mail.link.app}/confirm/"/>
</bean>
```

# User Guide
Here you can find some basic uses of IDEAS.

## How to create a workspace
To start using IDEAS workbench, first you will need to create a workspace. To do that, follow the steps below:

1.  Click on the top menu icon on the left. It will display the currently available workspaces.
2.  Click on "Add workspace". A modal window will appear.
3.  Insert the workspace name into the modal window and click on "Create". 
4.  Your new workspace will be created and loaded.

## How to create a project
Follow the steps below to create a project into a workspace:

1.  Go to the workspace you want to create the project by accessing the top left menu icon.
2.  Close menu (click off).
3.  Create a new project: `Menu ("+") > Create Project`. A modal window will appear.
4.  Insert the project name into the modal window and click on "Create".

## How to create a file
Follow the steps below to create a file into a project:

1.  Select which project you want to create the file.
2.  Create a new project: `Menu ("+") > Create "language" file`. A modal window will appear.
3.  Insert the file name into the modal window and click on "Create".

# Developer Guide

If you are developing on IDEAS, keep in mind this entire section. **(//TODO)**

#  Troubleshooting

##  SSL server
Be careful to copy and paste things on Tomcat guide, because the guide configures the server on port 8443.

##  PermGen

To Solve this failure: 

1.  In Eclipse, to go `Run Configurations`.
2.  Select the Tomcat server.
3.  Open the arguments tab.
4.  In the "VM arguments" section add the following line:

    `-Xms512m -Xmx1024m -XX: MaxPermSize = 256m`

5.  Click on "Apply" and re-launch the server.

##  Denied user access

By default, a database user has access to all servers. This is specified by the symbol "%" in the "Server" column.
In some cases it is necessary to indicate that the user explicitly has access to "localhost" server.

##  Problems with Maven or display

Sometimes Maven plugin for Eclipse does not behave well when you execute _mvn clean_ or _mvn install_ on a parent project, and it doesn't perform well the actions on children subprojects. 

If that is your case, you solve it by:

1.  Using the command line instead of the Maven plugin.
2.  Perform a _mvn clean_ and/or _mvn install_ on subprojects directly.

##  No class or method errors found at runtime

Sometimes Maven/Eclipse don't add the a jar correctly, for example in iagree-commons. 

You can solve it by:

1.  Right-click on Eclipse embedded server 
2.  Click on `Clean Tomcat Directory`.
3.  Right-click on Eclipse embedded server again and click on `Clean ...`.

## Projects problems

If the project isn't recognize as a web project, please, check if the `Project Facet` is correctly configured. To do that:

-  Right-click on the project, `Properties > Project Facets`

## Problem with _converters_ to deploy-app Ideas

We have detected an exception related to Spring converters when you try to deploy IDEAS application (not when you compile it).

Nowadays, we haven't found yet whence the problem comes. But we know that you can solve it by: 

1.  Executing `mvn clean install`
2.  Re-deploy IDEAS.

##  Eclipse and Maven

###  Eclipse doesn't display correctly the Web application even though everything seems to be well configured

-  In the servers tab, right-click on the server:
   -  Clean.
   -  Clean deploy.
-  In preferences/.../runtime environment > remove the used server.
-  Clean Maven project.
-  In the project properties, go to deployment assembly > Delete "maven dependences" and other projects (CAUTION: only dependency projects, no one else).
-  Close and re-open Eclipse.
-  Run Maven update in your project.
-  Run Maven install.
-  Check again deploy assembly that is in Maven Dependencies. If they are missing, add them.
-  Add new server (Servers tab) add the necessary projects.
-  If necessary, change the configuration in server.xml to accept SSL on port 8181.