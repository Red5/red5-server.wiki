# Speeding up Red5 start-up

## Red5 Server
While "slow startup" only affects a few instances, the majority of these may be fixed through an environmental variable to prevent `SecureRandom` from waiting for entropy. Use this environmental variable to trigger the use of a less random source of entropy: `-Djava.security.egd=file:/dev/./urandom`. Further details can be found at the following links:

[JDK-6366924](http://bugs.java.com/bugdatabase/view_bug.do?bug_id=6366924)

[How to solve performance problem with Java SecureRandom?](http://stackoverflow.com/questions/137212/how-to-solve-performance-problem-with-java-securerandom)


## Red5 Applications
To speed up red5 apps, I suggest reading through [this](https://wiki.apache.org/tomcat/HowTo/FasterStartUp) first as it covers Tomcat apps and they are very similar and also in most cases run within our embedded Tomcat container.