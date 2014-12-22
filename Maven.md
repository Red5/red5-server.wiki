## Building

A "normal" build is performed by executing:
```
mvn clean package
```

## Deploying builds to sonatype repository

This is for project team members only.
```
mvn clean deploy -P release
```

## Releases
https://oss.sonatype.org/content/repositories/releases/org/red5/

## Snapshots
https://oss.sonatype.org/content/repositories/snapshots/org/red5/