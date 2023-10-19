here's a cheat sheet of commonly used Maven commands:

## Project Lifecycle:

**mvn clean**: Delete the target directory and compiled classes.

**mvn validate**: Validate the project is correct and all necessary information is available.

**mvn compile**: Compile the source code.

**mvn test-compile:** Compile the test source code.

**mvn test:** Run tests using a suitable unit testing framework.

**mvn package:** Package the compiled code into a distributable format.

**mvn integration-test:** Process and deploy the package if needed into an environment.

**mvn verify:** Run checks to verify the package is valid and meets quality criteria.

**mvn install:** Install the package into the local repository for use as a dependency in other projects locally.

**mvn deploy:** Copies the final package to the remote repository for sharing with other developers and projects.

## Dependency Management:

**mvn dependency:copy-dependencies**: Copy project dependencies to a specified location.

**mvn dependency:list**: List all dependencies for the project.

**mvn dependency:tree**: Display the dependency tree for the project.

**mvn dependency:analyze**: Analyze the dependencies.

## Project Information:

**mvn help:describe -Dcmd=<goal>**: Describe the purpose of a plugin goal.

**mvn help:describe -Dplugin=<groupId>:<artifactId>**: Describe the purpose of a plugin.

**mvn help:active-profiles**: Display the list of active profiles.

## Project Reports:

**mvn site**: Generate a site report for the project.

**mvn surefire-report:report**: Generate a test report.

**mvn javadoc:aggregate**: Generate Javadocs for the project.

**mvn checkstyle:checkstyle**: Generate a Checkstyle report.

**mvn findbugs:findbugs**: Generate a FindBugs report.

## Custom Goals:

**mvn <plugin-prefix>:<goal>**: Execute a custom plugin goal.

These are some of the most common Maven commands, but there are many more. You can also specify additional options and parameters as needed for your specific project and goals. Don't forget to refer to the official Maven documentation for more details on each command and its options.