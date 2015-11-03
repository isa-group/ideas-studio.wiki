How to install IDEAS
--------------------

Follow this guide to install IDEAS into your system.

1.  **Install:**
    1.  Java JDK 6.
    2.  MySQL. You can use XAMPP.
    3.  Tomcat v7. You can also use XAMPP. It is **important** to use
        this version.

2.  **Configure:**
    1.  Tomcat server to work under SSL on port `8181`. To do that,
        follow the Quick Start guide as follow:
        <https://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html>.
    2.  IDEAS database:
        1.  Create a MySQL database called “ideas” and give privilegies
            for an username “ideasAdmin” and password “1d3454dm1n”.
            -   database name : `ideas`.
            -   username : `ideasAdmin`.
            -   password : `1d3454dm1n`.

        2.  Import [ideas\_db\_dump.sql] into the database
            created previously.

3.  If you already have a deployable IDEAS `.war` file, jump down to
    **step 6.2**. Otherwise, continue the following steps.
4.  **Install:**
    1.  Git: <https://git-scm.com/downloads>.
    2.  Maven:
        <https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html>.

5.  **Git clone** these projects:
    1.  IDEAS-Core: <http://clinker.isagroup.es/scm/git/IDEAS-Core> (to
        be change).
    2.  IDEAS-Studio: <http://clinker.isagroup.es/scm/git/IDEAS-Studio>
        (to be change).

6.  **Run**:
    1.  `mvn clean install` inside each folder created in the
        previous step. It is important to run it in the respective
        order: first IDEAS-Core and then IDEAS-Studio.
        1.  Once the previous commands have been executed, you can find
            IDEAS deployable `.war` file inside
            `/path/to/IDEAS-Studio/modules/ideas-app/target/`. Rename it
            to `IDEAS.war`

    2.  Tomcat v7:
        1.  for UNIX operating systems, execute the command
            `/path/to/<apache-tomcat-7.x.x>/bin/startup.sh`
        2.  for Windows, execute
            `\path\to\<apache-tomcat-7.x.x>\bin\startup.bat` or use
            XAMPP graphic tool.

7.  **Deploy** IDEAS `.war` file into Tomcat by copying it into
    `/path/to/<apache-tomcat-7.x.x>/bin/webapps/` folder.
8.  **Access** IDEAS deployed application with your browser by going to
    `https://localhost:8181/IDEAS`.

  [ideas\_db\_dump.sql]: https://github.com/isa-group/ideas/blob/gh-pages/ideas_db_dump.sql

How to deploy an IDEAS language module
--------------------------------------

1.  **Git clone** any of the available repository in the list below:
    -   IDEAS-Basic-module:
        <http://clinker.isagroup.es/scm/git/IDEAS-Basic-module> (to
        be change).
    -   IDEAS-iAgree-module:
        <http://clinker.isagroup.es/scm/git/IDEAS-Basic-module> (to
        be change).
    -   IDEAS-EXEMPLAR-module:
        <http://clinker.isagroup.es/scm/git/IDEAS-EXEMPLAR-module> (to
        be change).
    -   IDEAS-html-module:
        <http://clinker.isagroup.es/scm/git/IDEAS-html-module> (to
        be change).

2.  **Execute** `mvn clean install` inside the respective cloned project
    in the previous step.
3.  **Copy** the generated `.war` inside
    `/path/to/<IDEAS-xxx-module>/languages/ideas-xxx-language/target/`
    to Tomcat’s `webapps/` folder.
4.  **Run** Tomcat.