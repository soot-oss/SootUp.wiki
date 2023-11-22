## Branches  

Currently, Soot follows the [git-flow branching model](http://nvie.com/posts/a-successful-git-branching-model/). This means that there are two main branches, master and develop. Master usually only points to stable release versions. Most people use the develop branch to get hands-on latest features but only in beta version, that gets updated on daily basis. On release, the stable develop version is merged into the Master branch.

For new features and fixes, please create a new branch with a corresponding prefix (e.g., `fix/someFixBranch, feature/someFeatureBranch`.

## Pull Request  

To fix a problem in Soot or to contribute to Soot you can fork the Soot project on GitHub. This will generate a personal cloned repository for you to work on. To reincorporate your changes into Soot after they have been completed and tested, just send us a [pull request](https://help.github.com/articles/using-pull-requests). This will allow us to review your changes and merge them into the develop branch.
Please read [this](https://github.com/secure-software-engineering/SootUp/issues/98) before submitting pull request. 


### Guidelines for Pull Requests
* Please write description of the pull request
* Please link the associated Issue https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue
* Please keep the pull request as small as possible
* Please keep the pull request with one intention (one feature)
* Please commit stepwise
* Please communicate with other people who are currently working on different branches before refactoring
* Unless it is a working in progress pull request, please ensure all tests pass before you submit it


### Style guidelines

Pull requests will have to conform to [Google's Java Style Guide](https://google.github.io/styleguide/javaguide.html). Our build server will reject pull requests that do not comply with our guidelines.

A tutorial on how to apply automatic formatting and style enhancements can be found [here](https://github.com/secure-software-engineering/SootUp/wiki/Formatting).

Compliance with our guidelines is ensured by the Maven Checkstyle plugin. One can run the checks by invoking `mvn com.coveo:fmt-maven-plugin:check`.
Our build server will reject pull requests with existing violations. Run `mvn com.coveo:fmt-maven-plugin:format` to format the code automatically.

### License header

Newly created classes will have to have a [correct license header](https://github.com/secure-software-engineering/SootUp/wiki/License-Header) right after the _package declaration_ of the class. Our build server will reject pull requests with missing license headers. The license check can be run locally by invoking `mvn license:check-file-header` or during the `verify` phase.

**Make sure that `mvn clean verify` terminates successfully before setting up a pull request or committing to the repository directly!**
