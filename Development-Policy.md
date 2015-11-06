IDEAS-Studio uses git-flow philosophy. Please, read this [guide](http://danielkummer.github.io/git-flow-cheatsheet/) carefully before start.

If this is your first time working with IDEAS-Studio, clone the IDEAS-Studio repository: https://github.com/isa-group/ideas-studio.git

## Recommendations

* Use [SourceTree](https://www.sourcetreeapp.com/) to handle repositories
* Use [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/marsr) to run _ideas-app_ tests.
* For [[IDEAS-Studio_policies#Integration tests|integration-tests]]:
  * **Install** [Firefox v32.0](https://ftp.mozilla.org/pub/mozilla.org/firefox/releases/32.0/) to run integration-tests, otherwise the automated tests won't run properly with `selenium` actual version.
  * **Deactivate** `Firefox` automatic updates: `Preferences > Advanced` and in `Firefox updates` section disable the automatic update.
  * **Execute** `maven clean install` on _ideas-iagree-language_ and _ideas-html-language_ before running these tests to have available the required modules for testing.
If you still do not have the iAgree and HTML IDEAS modules installed, follow these guides: [Get started](http://clinker.isagroup.es/redmine/projects/568d737c/wiki/Gu%C3%ADa_Get_Started) and [How to create a new module](http://clinker.isagroup.es/redmine/projects/568d737c/wiki/Gu%C3%ADa_para_crear_un_nuevo_m%C3%B3dulo)

## Developers

### New features

![developers policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/img/dev-policy.png)
[Developers policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/doc/dev-policy.txt)

1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) in GitHub and describe the feature that will be available. [Link](https://guides.github.com/features/issues/#filtering) this issue to the current milestone. Copy the #id of the issue (i.e. #224).
2. If you decide to work on this feature/bug, [assign it](https://guides.github.com/features/issues/#filtering) to you.
3. While you are developing, be aware of _develop_ remote branch updates by merging them into your branch. If there is any conflict, resolve it.
4. Run IDEAS tests.
5. This execution will generate some test result files. *Check* if the tests have been successful by *opening* `target/failsafe-reports/*.xml` JUnit file with Eclipse. If there is any test error, fix it before going to the next step. *Rename* the file generated in `ideas-app/src/test/QA` by changing "`000`" to your `featureID` obtained in the step 1. Also, *copy* `target/failsafe-reports/*.xml` _JUnit_ file to `ideas-app/src/test/QA` with the same name of testresult file.
This file will be used by the release manager to check if all tests execution were right.
6. *Merge* the feature branch into _develop_ *without deleting the branch* and change issue status to `resolved`.

### Resolving bugs

All bugs must be solved in the same way as a [feature](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#new-features)


## Release Manager

![release manager policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/img/rm-policy.png)
[Release manager policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/doc/rm-policy.txt)

Make sure that the corresponding milestone exists in GitHub.

1. View every developer `src/test/QA/<featureID>-testresult.txt` files and *verify* none contain any failed test or any exception thrown.
  * If everything is ok, *start a new release* and go to step 2.
  * otherwise, re-open the corresponding issue and *notify* the developer.
2. Check if `studio-configuration.json` it's alright and update with new languages modules if necessary.
Make sure everything is working properly and that these changes corresponds to the new release.
3. Run the local project that will be released and check that everything is fine by running the integration-tests. Check test results.
4. Add a _QA test result_ obeying the pattern: `src/test/QA/v<releaseVersion>-testresult.txt`
5. Update `CHANGELOG.txt` with the latest features and bugfixes available on the release.
6. Update version in `IDEAS-Studio/pom.xml`.
7. [Deploy IDEAS pre-production](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#deploying-ideas-pre-production) and check that everything works fine on remote. If everything is OK, [deploy the release](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#deploying-the-release)
8. Once you have finished the release, close this milestone and create the next milestone.
9. *Inform* all developers about the new IDEAS release.

### Deploying IDEAS pre-production

Follow the steps below to create IDEAS pre-production WAR:

Create IDEAS-Preproduction war (ideasPre.war):
<pre>mvn clean install -Dapplication.mysqlDB=ideasPre -Dapplication.mysqlUser=root -Dapplication.mysqlPass=C@isa.DRUPAL19$ -Dmail.link.app=ideas-pre -Dmail.link.baseURI=https://labs.isa.us.es -Dmail.link.port=8181 -Drepo_base_uri=/var/local/apache-tomcat-7.0.57/ideas-repo-pre/</pre>

[Deploy this war](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#deploying-the-release) as described below.

### Deploying the release

Follow the steps below to deploy the release:

1. Connect to remote by SSH using your user and password. For Windows, you can use [PuTTY](http://www.putty.org/), and for UNIX systems you can use the Console.
<pre>
$ ssh &lt;user&gt;@labs.isa.us.es
</pre>
2. Execute the command `logIdeas`
<pre>
$ logIdeas
</pre>
Now you can see all server log notifications. You will use that to be sure that there is no error on server execution.
3. Localise the `.war` files that have been modified for the new release.
4. Connect to remote by FTP and overwrite these `.war` files in the path: `/var/local/apache-tomcat-x.x.x/webapps/`. Tomcat will hot deploy `.war` files.
5. Check out if the server deployed all `.war` files. If not, you can force the server to deploy them all by restarting server. To do that:
  1. Open another SSH connection, like you did on the first step.
  2. Using this new SSH connection, execute: 
<pre>
$ cd /var/local/apache-tomcat-x.x.x/
$ sudo ./shutdown.sh
</pre>
Then:
<pre>
$ sudo ./startup.sh
</pre>
The server will run everything from scratch. It might take a few minutes to start up again. Meanwhile, you can check that everything works correctly by viewing the `logIdeas`.