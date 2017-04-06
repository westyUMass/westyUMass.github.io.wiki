The idea is to start using Gradle and Maven instead of ant. 
We now have gradle.build files under GNS and gigapaxos. 
The initial implementation is designed to provide the exact same functionality as our build.xml.

Gradle has a java plugin with it's own conventions, but our conventions are different so some of what is
in the gradle.build is extra code to conform to our conventions.

For info on the gradle java plugin see <https://docs.gradle.org/current/userguide/tutorial_java_projects.html>

What is currently done in both GNS and gigapaxos is:

- dependencies - Maven manages your library dependencies so you don't need to manually maintain 'lib' directories
- fat jar creation, copying jars to standard location, symbolic linking
- fetching gpServer and friends
- publishing jar archives locally
- integration with travis (and running the tests that travis runs) - travis.yml has been updated to use the gradle wrapper instead of ant

What remains to be done in both systems is translating remaining tests (as necessary), and translating tasks for compile_eclipse in GNS, javadoc, revision, major, minor.

Also to be done is publishing gigapaxos and GNS jars to some remote repository. You'll notice that GNS is still using local gigapaxos jar. This is because travis won't be able to find gigapaxos until it's somewhere other than your local maven.

Once the transition is done and everything is ported we should be able to remove the 'lib' directory and the build.xml file.

**Question: How to import into Eclipse? I currently use import from build.xml.**

This page describes an Eclipse plugin: <https://marketplace.eclipse.org/content/buildship-gradle-integration>

Latest changes are in GNS westy-gradle branch and my gigapaxos fork.