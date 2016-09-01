**JDK version:** JDK 7

**Update version**

Project poms:
```bash
mvn versions:set -DnewVersion=$VERSION
```
Red5 class:
 1. Go to red5-server-common repo
 1. Open Red5.java and update the version data
 1. Save, commit, push

**Build order**

 1. red5-io
 2. red5-server-common
 3. red5-client
 4. red5-service
 5. red5-server

**Maven command**
```bash
MVN_OPTS="-Dproject.version=$VERSION -Dred5-server.version=$VERSION -Dmaven.test.skip=true -Dmaven.compiler.fork=true -Dmaven.compiler.executable=/usr/lib/jvm/java-7-openjdk-amd64/bin/javac"
export MVN_OPTS
mvn $MVN_OPTS clean deploy -P release >deploy.log 2>&1
```

**Update Javadocs**
Online docs are located here: https://github.com/Red5/red5.github.io/tree/master/javadoc
and are [available here](http://red5.org/javadoc)