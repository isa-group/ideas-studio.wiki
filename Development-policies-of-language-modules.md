# Development policies for language modules.

Ideas-studio developers focus efforts on two goals: simplicity (so people can actually use the platform) and robustness (so they create things that work). They also attempts to provide a well-designed, maintainable, and stable library for the future.

This means:

* focusing on official standards
* emphasizing API design
* emphasizing real use cases over theoretical possibilities

For those people who want to help to improve this project, we propose the development policy presented below.


Language modules use git-flow philosophy. Please, read these guides carefully: [git-flow cheatsheet](http://danielkummer.github.io/git-flow-cheatsheet/) and [a successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/). We recommend you to use [SourceTree](https://www.sourcetreeapp.com/) to handle repositories.

## Style guidelines

Please, follow these rules in order to make your code easy to read and understand by everybody.

* Comments and logs should be in English
* Remove unuseful comments
* Use _Logger_ instead of _System.out.print_
* Fully qualify imports
* Remove unused imports
* Try to keep your code without warnings
* Don't ignore exceptions
* Don't catch generic exception

More about java code style [here](http://google-styleguide.googlecode.com/svn/trunk/javaguide.html)

## Reporting bugs

If you've found a bug, please add it to the issue tracker. The more specific you can be about the steps that lead to the problem, the better.

If a bug has been reported in the forums, feel free to copy it into the issue tracker. Summarize the issue and link to the original forum posting.

## First steps

If this is your first time working with a language module, clone the repository:
For instances, ideas-iagree-module
* HTTPS: https://github.com/isa-group/ideas-iagree-module.git
* SSH: git@github.com:isa-group/ideas-iagree-module.git

![gitflow](https://raw.githubusercontent.com/wiki/isa-group/aml/resources/img/dev-policy.png)

Design by [PlantUML](http://plantuml.com/plantuml/).

* Open a "new issue" in GitHub and describe the feature that will be available. 
[Link](https://guides.github.com/features/issues/#filtering) this issue to the current milestone. Copy the #id of the issue (i.e. #224). If you decide to work on this feature/bug, assign it to you.
* Use SourceTree to create a new feature branch or use the following git flow command:
<pre>git flow feature start "#featID-title"</pre>
![new feature](https://raw.githubusercontent.com/isa-group/aml/gh-pages/images/wiki-new-feature.gif)
* While you are developing, be aware of _develop_ remote branch updates by pulling them into your branch. If there is any conflict, resolve it.
* Create a new test in the tests folder to test the new feature of fix. Follow this [way](https://github.com/isa-group/ideas-studio/wiki/Creating-a-new-module#integration--testing).
* Run mvn test command.
* Create file _#featureName.testresult_ under QA directory (if it does not exit, create it in test folder) with the result of the tests.
* Create the pull request.

![pull-request](https://raw.githubusercontent.com/isa-group/aml/gh-pages/images/wiki-pull-request.gif)

The following keywords will [close an issue](https://help.github.com/articles/closing-issues-via-commit-messages/) via commit message:

* close
* closes
* closed
* fix
* fixes
* fixed
* resolve
* resolves
* resolved

## Ideas-studio integration

1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) containing the information of the updated module:
  * **issue name**: "[updated module] ideas-module-<module id>".
  * **issue description**: Include collaborator(s) account username(s) of github.

2. Upload war of language module on public site, for instance Google drive.

3. Close the issue on ideas-studio and indicate in issue description the url of war of language module.


## Resolving bugs

All bugs must be solved in the same way as a [feature](https://github.com/isa-group/ideas-studio/wiki/Development-Policy#new-features)
# 