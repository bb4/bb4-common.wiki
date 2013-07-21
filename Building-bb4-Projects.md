These are detailed instructions on how to build bb4 projects. 

### Prerequisites
If you have not already done so, install the following
* [Java Development Kit JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Make sure you get the JDK and not the JRE. 1.6 or higher will work. After installing set the JAVA_HOME environment variable to point to the install location.
* [Git](http://git-scm.com/) - When installing you should be able to just accept all the defaults. Though not required, you should consider creating your own GitHub account. 
* [Gradle](http://www.gradle.org/) - Follow the [installation instructions](http://www.gradle.org/docs/current/userguide/installation.html).
* [Intellij IDEA](http://www.jetbrains.com/idea/download/) - The free community edition is fine. Eclipse will work also, but Intellij is a better IDE.

### Building
Once you have the prerequisites, these are the step to build.
1.  Clone the git repository using a command like 'git clone https://github.com/barrybecker4/bb4-common.git'
1. Run "gradle build" at the root. This will compile and test all the code.
1. Run "gradle tasks" to see what tasks are available. If its not a library project, there should be tasks that will run applications directly. Also try running "gradle --gui" to open an application showing all gradle tasks.
1. If you want to view and edit files in Intellij, run "gradle idea". Next, open Intellij IDEA and open the top level folder containing the bb4 project. All gradle tasks can be run from within Intellij (using JetGradle on the right).

1. kljhkj
1. lk;lkl;k

### Additional notes
* If you are an admin and have permissions to release new versions (rare), then you will need to specify your credentials in a ~/.gradle/gradle.properties files. This file should not be checked into version control.
* Intellij hints
   - If you change gradle configuration, you may need to run "gradle cleanIdea idea" to make sure Intellij configuration is up to date.
   - Update Project Structure | Project SDK so that the JDK points to the install location of your JDK. This usually happens automatically.
   - In Intellij | project structure, select SDK and compiler output path to be something like "output"
   - In Intellij | settings |compiler, verify ?*.au is in the patterns list,
   and -ea (fenable assertions) is in the JVM param list.
   - All runable classes can be run or debugged from within intellij by right clicking on them.
* Contact barrybecker4<at>yahoo.com if you have questions or comments.