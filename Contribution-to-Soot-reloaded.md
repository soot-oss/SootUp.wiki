## Branches  

Currently, Soot-reloaded follows the [git-flow branching model](http://nvie.com/posts/a-successful-git-branching-model/). This means that there are two main branches, master and develop. Master usually only points to stable release versions. Most people use the develop branch to get hands-on latest features but only in beta version, that gets updated on daily basis. On release, the stable develop version is merged into the Master branch.

## Pull Request  

To fix a problem in Soot-reloaded or to contribute to Soot-reloaded you can fork the Soot-reloaded project on GitHub. This will generate a personal cloned repository for you to work on. To reincorporate your changes into Soot-reloaded after they have been completed and tested, just send us a [pull request](https://help.github.com/articles/using-pull-requests). This will allow us to review your changes and merge them into the develop branch.

Pull requests will have to conform to our coding style guidelines which are _as close as possible_* to the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). Our build server will reject pull requests that do not comply with our guidelines.

Tutorials on how to apply automatic formatting and style enhancements can be found here:
* [Eclipse](https://github.com/secure-software-engineering/soot-reloaded/wiki/Formatting-for-Eclipse)
* [IntelliJ Idea](https://github.com/secure-software-engineering/soot-reloaded/wiki/Formatting-for-IntelliJ)

Compliance with our guidelines is checked by the Maven Checkstyle plugin. One can run the checks by invoking `mvn validate`.
By default, Maven will not fail but only report violations to our guidelines. However, our build server will reject the build if a pull request with existing violations is checked in. To mimic this behavior execute Maven with the `-Dcheckstyle.failOnViolation=true` argument.
To disable the style checks completely (e.g., to improve build performance) use Maven's `-Dcheckstyle.skip` argument.

**Make sure that `mvn test -Dcheckstyle.failOnViolation=true` terminates successfully before setting up a pull request or committing to the repository directly!**

---