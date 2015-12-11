IDEAS-Studio uses git-flow philosophy. Please, read this [guide](http://danielkummer.github.io/git-flow-cheatsheet/) carefully before start.

If this is your first time working with IDEAS-Studio, clone the IDEAS-Studio repository from ```https://github.com/isa-group/ideas-studio.git```

Add _.classpath_, _.project_ and all files under _.settings_ folder to gitignore.

## Requirements

  * **Download** `settings.xml` and place it on M2_HOME.
  * For running integration-tests: **Execute** `maven clean install` on _ideas-plaintext-language_ to have available the required module for testing.

## Developers

### New features

![developers policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/img/dev-policy.png)

[Developers policy diagram](https://github.com/isa-group/ideas-studio/wiki/resources/doc/dev-policy.txt)


1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) in GitHub and describe the feature that will be available. [Link](https://guides.github.com/features/issues/#filtering) this issue to the current milestone. Copy the #id of the issue (i.e. #224).
2. If you decide to work on this feature/bug, [assign it](https://guides.github.com/features/issues/#filtering) to you.
3. While you are developing, be aware of _develop_ remote branch updates by pulling them into your branch. If there is any conflict, resolve it.
4. Deploy IDEAS and `ideas-plaintext-module` on local. Remember to update your `studio-configuration.json` if necessary. Then, under `src/test/java/` execute `TestSuiteFull.java` JUnit class to run all tests.
5. Once the tests running is over and there is **no error**, copy all test log results into a .txt file in `src/test/QA` folder following the pattern `<id>-testresult.txt`.
For example, if you're working in the issue #224, name the QA file 244-testresult.txt.
This file will be used by the release manager to check if all tests execution were right.
6. *Merge* the feature branch into _develop_ **without deleting the branch** and close the issue.

### Create and deploy new modules

1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) containing the information of the new module:
  * **label**: "new module".
  * **description**: module ID. 
  * _OPTIONAL_. Include collaborators.

2. When release manager has created the new github repository, he will give you the new repository information via issue response. You will have to commit your changes to this repository.

3. When you have finished working on the module, create module tests:  
  To create a json-based module test, create a new empty controller that extends from _BaseTestModuleController_. This controller will use the default configuration, so it is required that you comply with this structure:
  * Create a package _tests_ under _src/main/resources/_ folder.
    * Create a new file called _tests.json_. [Example of _tests.json_](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#example-of-testsjson-from-iagree-template-language).
  * Create a package _tests.resources_ 
    * Put here your resource files. [Example of test structure](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#example-of-test-structure). 
    
  According to the _tests.json_ file, you have to specify 6 parameters:
  * **id**: specify an id for this test case.
  * **description**: description of the module operation to test.  
  * **opUri**: module operation URI (it usually follows this pattern: _/language/operation/[operation id]/execute_)
  * **opMethod**: http method of the operation controller (_GET_, _POST_, etc.)
  * **parameters**: specified parameters for the module operation
    * **id**: module operation id.
    * **content**: this field is not required since here we will load the content of the _fileUri_ parameter automatically.
    * **fileUri**: URI of the resource file required by this test. (it has to follow this pattern: _/tests/resource/[file extension]/[file name]_
  * **results**: it contains the valid response returned by the _executeOperation_ method of your language controller. If more than one are specified, new response will be compared with each one.
    * **status**: response status (_OK_, _OK_PROBLEMS_, etc.).
    * **message**: response message.
    * **htmlMessage**: response message with html content.
    * **data**: data returned by executing this operation.
    * **context**: response context.
    * **fileUri**: URI of the resource file used by this operation.
    * **annotations**: annotations information to show in the editor.
    * **customStruct**: additional custom structure data.

4. In the _ideas-studio_ project, update the _studio-configuration_ file by adding the new module information in the _languages_ section:
  * **Module ID**, i.e. "iagree-template-language".
  * **Module URI**, i.e. "/ideas-iagree-template-language".

5. Open a Pull Request to commit the new studio-configuration.

6. Send module WAR to release manager.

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
  * Under `src/test/java/` execute `TestSuiteFull.java` JUnit class and check that everything is fine on local server.
4. Update `CHANGELOG.txt` with the latest features and bugfixes available on the release.
5. Update version in `IDEAS-Studio/pom.xml`.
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

### Deploying IDEAS pre-production

Use releaseDeployer.sh in preproduction mode:
  * Place this script on the root directory of ideas-studio application.
  * Run the following command:
<pre>releaseDeployer.sh pre [target_war_name] [server_url]</pre>

1. Type "y" or "n" depending whether you've built the jars of ideas-repo and ideas-base-module.
2. By default, it will be used ideas-repo-pre repository.
3. Specify the database table name.
   <pre>By default: ideasPre</pre>
  * There are two default databases:: ideas and ideasPre
4. Specify the database user.
   <pre>By default: root</pre>
5. Specify the database user password.
6. Specify the SSH server user.
7. Specify the SSH server password.
8. In the end, you must see a message like this: "/path/to/releaseDeployer.sh: has finished"

### Deploying IDEAS production

Use releaseDeployer.sh in production mode:
  * Place this script on the root directory of ideas-studio application.
  * Run the following command:
<pre>releaseDeployer.sh prod [target_war_name] [server_url]</pre>

1. Type "y" or "n" depending whether you've built the jars of ideas-repo and ideas-base-module.
2. By default, it will be used _ideas-repo_ repository.
3. Specify the database table name.
   <pre>By default: ideas</pre>
  * There are two default databases:: ideas and ideasPre
4. Specify the database user.
   <pre>By default: root</pre>
5. Specify the database user password.
6. Specify the SSH server user.
7. Specify the SSH server password.
8. In the end, you must see a message like this: "/path/to/releaseDeployer.sh: has finished"


## Attached

### Example of _tests.json_ (from iagree-template-language)
```json
[
    {
        "id": "valid",
        "description": "Execute the valid operation for a valid document",
        "opUri": "/language/operation/checkConsistency/execute",
        "opMethod": "POST",
        "parameters":
                {
                    "id": "checkConsistency",
                    "content": "",
                    "fileUri": "/tests/resource/at/iagree-core"
                },
        "results": [
            {
                "status": "OK",
                "message": "<pre><b>The document is consistent.</b></pre>",
                "htmlMessage": null,
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/at/iagree-core",
                "annotations": null,
                "customStruct": null
            }
        ]
    },
    {
        "id": "inconsistent",
        "description": "Execute the valid operation for an inconsistent document",
        "opUri": "/language/operation/checkConsistency/execute",
        "opMethod": "POST",
        "parameters":
                {
                    "id": "checkConsistency",
                    "content": "",
                    "fileUri": "/tests/resource/at/iagree-inconsistent"
                },
        "results": [
            {
                "status": "OK_PROBLEMS",
                "message": "<pre><b>The document is not consistent.</b>\n[C3, C2]</pre>",
                "htmlMessage": null,
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/at/iagree-inconsistent",
                "annotations": null,
                "customStruct": null
            },
            {
                "status": "OK_PROBLEMS",
                "message": "<pre><b>The document is not consistent.</b>\n[C2, C3]</pre>",
                "htmlMessage": null,
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/at/iagree-inconsistent",
                "annotations": null,
                "customStruct": null
            }
        ]
    },
    ...
]
```

### Example of test structure

![iagree-template-language test structure](https://i.gyazo.com/3bad35de61dc94aaabd13a8fe52e721a.png)