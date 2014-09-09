## Build Failure
If you get this error:
`[ERROR] Failed to execute goal org.apache.maven.plugins:maven-assembly-plugin:2.4:single (make-assembly) on project red5-server: Failed to create assembly: Error adding file to archive: /Users/[user name]/git/red5-server/red5-server/target/dependency/red5-service-1.0.2-RELEASE.jar isn't a file. -> [Help 1]
`

Pull the dependencies and run it again

`mvn dependency:copy-dependencies`