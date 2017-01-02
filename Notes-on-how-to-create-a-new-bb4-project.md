These are the steps I followed to create a new bb4 opensource module from code that I had in a large gradle muli-project subversion repository hosted by [ProjectLocker](http://projectlocker.com/). ProjectLocker suited my purposes very well for a long time, but now that I want to open-source by game/puzzle/simulation code, it makes sense to migrate it to GitHub and separate it out into standalone projects with dependencies and published artifacts. There are still some incubating projects there as well as a project that builds the portion of my website that shows [all the applets](barrybecker4.com/applets).

Here are the steps I followed. Many of these steps only need to be done the first time.

1. Followed this [article on how to create a new Github project](https://help.github.com/articles/create-a-repo). I researched ways to migrate subprojects from the multi-project subversion repository to git so that the history could be maintained, but in the end it seemed like too much trouble, so I just created new git repositories on GitHub.
   - Checked 'create README' and java .gitignore so those files would be in the initial repository.
   - Cloned that repo locally and added the files from the projectlocker repo
   - In the build.gradle file 
      - update the version (so something like '1.1' or appropriate) 
      - add group = 'com.barrybecker4'
      - apply from: 'https://raw.github.com/barrybecker4/bb4-common/master/bb4.gradle'
   - run a local gradle build before committing and pushing.
   - run gradle idea and open in Intellij
   - commit and push to github repo
1. Followed the [Sonatype OSS Maven Repo guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide) in order to 
   - setup a sonattype account
   - submit a [Jira ticket](https://issues.sonatype.org/browse/OSSRH) so that I can have a place to publish the project artifacts.
   - created a GHB key pair
   - publish the artifacts and promote them. If the version has -SNAPHOT in the name, then the artifact will go to the snapshot repo instead of the release repo.
   - note: all this only needed to be done once. The creation of successive bb4 projects was much less effort.
1. Followed this [article on Gradle Sonatype deployment](http://jedicoder.blogspot.com/2011/11/automated-gradle-project-deployment-to.html) to find out how to automatically sign the artifacts and deploy them to the staging repo with gradle.
1. Run 'gradle publishArtifacts' to publish signed artifacts to the sonatype repo. My credentials are stored in box.net.
1. Go to https://oss.sonatype.org and promote staged artifacts to release artifacts (close staged repo, then promote) so that other projects can add dependencies like 'com.barrybecker4:bb4-common:1.x'  and retrieve them from 'https://oss.sonatype.org/content/repositories/releases'. The artifacts can be browsed at https://oss.sonatype.org/content/repositories/releases/com/barrybecker4/bb4-XXX/X.X/
1. In the applets project hosted on projectlocker
   * replaced the dependencies with the jar from sonatype
   * removed the subproject and its references (like the one in settings.gradle at the root).
   * update the jar references in the html properties file used for deployment (in buildSource).
1. During development all projects will use SNAPSHOT releases. When it comes time to actually release a final version, remove the SNAPSHOT from the version, 'do gradle publishArtifacts', then in [sonatype](https://oss.sonatype.org), go to staging repositories and close (then drop) the repository.

## Additional notes and gotchas
* When building with SNAPSHOTS in gradle, I found it necessary to use <code>--refresh-dependencies</code> in order to be sure that the most recent snapshot was pulled from the Sonatype repo.