IDEAS-Studio uses git-flow philosophy. Please, read this [guide](http://danielkummer.github.io/git-flow-cheatsheet/) carefully before start.

If this is your first time working with IDEAS-Studio, clone the IDEAS-Studio repository from ```https://github.com/isa-group/ideas-studio.git```

Add _.classpath_, _.project_ and all files under _.settings_ folder to gitignore.

## Requirements

  * Running integration-tests with selenium: 
    * Build ideas-plaintext-language by executing `mvn clean install`.
    * Download and install [chromedriver](https://sites.google.com/a/chromium.org/chromedriver/downloads) latest version.

## Developers

### New features

![developers policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/img/dev-policy.png)

[Developers policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/doc/dev-policy.txt)


1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) in GitHub and describe the feature that will be available. [Link](https://guides.github.com/features/issues/#filtering) this issue to the current milestone. Copy the #id of the issue (i.e. #224).
2. If you decide to work on this feature/bug, [assign it](https://guides.github.com/features/issues/#filtering) to you.
3. While you are developing, be aware of _develop_ remote branch updates by pulling them into your branch. If there is any conflict, resolve it.
4. Deploy IDEAS and `ideas-plaintext-module` on local. Remember to update your `studio-configuration.json` if necessary. Then, execute `src/test/java/TestSuiteCore.java` JUnit class to run all developer tests.
5. Once the tests running is over and there is **no error**, copy all test log results into a .txt file in `src/test/QA` folder following the pattern `<id>-testresult.txt`.
For example, if you're working in the issue #224, name the QA file 244-testresult.txt.
This file will be used by the release manager to check if all tests execution were right.
6. *Merge* the feature branch into _develop_ **without deleting the branch** and close the issue.

### Resolving bugs

All bugs must be solved in the same way as a [feature](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#new-features)

## Release Manager

![release manager policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/img/rm-policy.png)

[Release manager policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/doc/rm-policy.txt)


You will need the **releaseDeployer.sh**. If you have not this file, please contact with IDEAS admin.
Before starting, you must check that all issues belonging to this milestone are closed.

1. View `src/test/QA/<featureID>-testresult.txt` files belonging to the issues involved in this milestone and *verify*:
  * None contain any failed test or any exception thrown.
  * Test execution was made using the current version of `ideas-studio`.
  * If everything is ok, *start a new release (git flow release start [releaseName]; release name must follow the pattern: vX.X.X)* and go to step 2.
  * Otherwise, re-open the corresponding issue and *notify* the developer.
2. Check if `studio-configuration.json` it's alright and update with new languages modules if necessary.
3. Deploy both IDEAS and module wars and start the local server:
  * Import developer TestCase into the corresponding TestSuite (Full, Core or both).
  * Execute `src/test/java/TestSuiteFull.java` JUnit class and check that everything is fine on local server.
4. Update `CHANGELOG.txt` with the latest features and bugfixes available on the release.
5. Update version in `ideas-studio/pom.xml`.
6. [Deploy IDEAS pre-production](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#deploying-ideas-pre-production) and check that everything works fine on remote.
  * Change test environment to `REMOTE` in `selenium-general.properties`.
  * Maven clean and build `ideas-studio` project.
  * Under `src/test/java/` execute `TestSuiteFull.java` JUnit class and check that everything is fine on remote server. 
  * Copy the console output.
7. If everything is OK
  * Add a _QA test result_ obeying the pattern: `src/test/QA/v<releaseVersion>-testresult.txt` with the content of the previous step.
  * Discard your changes in `selenium-general.properties`.
  * [Deploy IDEAS production](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#deploying-ideas-production).
8. Finish the release (_git flow release finish_), close this milestone and create the next milestone.
9. Update badges and sidebar on wiki page.
10. *Inform* all developers about the new IDEAS release.

**Troubleshooting:**
* If you're running `releaseDeployer.sh` on Windows, set `settings.repo_base_uri` variable with the absolute path of ideas files repository (ideas-repo) before running the script. Otherwise, IDEAS will set `ideas-repo` directory on `/path/to/tomcat/bin/ideas-repo`.

### Deploying IDEAS pre-production

Use releaseDeployer.sh in preproduction mode:
  * Place this script on the root directory of ideas-studio application.
  * Run the following command:
<pre>releaseDeployer.sh pre [war_version] [war_name] [server_url]</pre>

1. Type "y" or "n" depending whether you've built the jars of ideas-repo and ideas-base-module.
2. By default, it will be used ideas-repo-pre repository.
3. Specify the database table name.
   <pre>By default: ideasPre</pre>
  * There are two default databases: ideas and ideasPre
4. Specify the database user.
   <pre>By default: root</pre>
5. Specify the database user password.
6. Specify the SSH server user.
7. Specify the SSH server password.
8. In the end, you must see a message like this: "/path/to/releaseDeployer.sh: has finished".
9. Connect to server by ssh and execute "path/to/clone.sh" script and answer the corresponding question by typing "y" or "n".
10. Now go to "path/to/webapps/" folder and create the corresponding symbolic link for [war_name] new version located in "path/to/all-versions-ideas".
<pre>ln -s /path/to/all-versions-ideas/[war_name]-v[war_version].war /path/to/webapps/[war_name].war</pre>

### Deploying IDEAS production

Use releaseDeployer.sh in production mode:
  * Place this script on the root directory of ideas-studio application.
  * Run the following command:
<pre>releaseDeployer.sh prod [target_war_name] [server_url]</pre>

1. Type "y" or "n" depending whether you've built the jars of ideas-repo and ideas-base-module.
2. By default, it will be used _ideas-repo_ repository.
3. Specify the database table name.
   <pre>By default: ideas</pre>
  * There are two default databases: ideas and ideasPre
4. Specify the database user.
   <pre>By default: root</pre>
5. Specify the database user password.
6. Specify the SSH server user.
7. Specify the SSH server password.
8. In the end, you must see a message like this: "/path/to/releaseDeployer.sh: has finished".
9. Connect to server by ssh and execute "path/to/clone.sh" script and answer the corresponding question by typing "y" or "n".
10. Now go to "path/to/webapps/" folder and create the corresponding symbolic link for [war_name] new version located in "path/to/all-versions-ideas".
<pre>ln -s /path/to/all-versions-ideas/[war_name]-v[war_version].war /path/to/webapps/[war_name].war</pre>