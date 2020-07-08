Our project's build system is Gradle.

We use Gradle in order to resolve dependencies, run unit tests, and distribute a runnable jar of S.P.A application.

The CI job can be seen here: [Build SPAApplication](https://github.com/haimadrian/SE-Java-Project/actions?query=workflow%3A%22Build+SPAApplication%22)

The CI job is triggered on every push to a branch or merge to master.

During the build we run unit tests and see the report at the console of the job. In case a unit test fails, the job fails and an email is being sent to the developers.

Example of execution:<br/>
![AbstractView](https://github.com/haimadrian/SE-Java-Project/blob/master/Wiki/CI/AbstractView.png)
<br/>
![Gradle](https://github.com/haimadrian/SE-Java-Project/blob/master/Wiki/CI/Gradle.png)
<br/>
![Summary](https://github.com/haimadrian/SE-Java-Project/blob/master/Wiki/CI/Summary.png)