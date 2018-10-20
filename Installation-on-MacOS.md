## Install JDK

[Linux 32-bit installation instructions](https://www.java.com/en/download/help/linux_install.xml)

[Linux 64-bit installation instructions](https://www.java.com/en/download/help/linux_x64_install.xml)

## Create directory for Red5

```sh
sudo mkdir -p ~/Documents/tools/red5-server
```

## Set environment variable for Red5

```sh
cd ~/
vi .bash_profile
```

```sh
export JAVA_HOME=`/usr/libexec/java_home`  <-- ` is not a Apostrophe. It's a Grave.
export RED5_HOME=~/Documents/tools/red5-server
PATH=$JAVA_HOME:$RED5_HOME:$PATH
```

```sh
source .bash_profile
```

## Get the latest tarball for Red5

 * Browse to [Red5 Server Releases](https://github.com/Red5/red5-server/releases)
 * Scroll to "Latest Release"
 * Download the tar.gz
 * Copy to RED5_HOME
 * Expand the tarball

[red5-server v1.0.9-RELEASE tar](https://github.com/Red5/red5-server/releases/download/v1.0.9-RELEASE/red5-server-1.0.9-RELEASE.tar.gz)

[red5-server v1.0.9-RELEASE zip](https://github.com/Red5/red5-server/releases/download/v1.0.9-RELEASE/red5-server-1.0.9-RELEASE.zip)

## Start the server

```sh
./red5.sh start
```

## Stop the server

```sh
./red5.sh stop
```

## Restart the server

```sh
./red5.sh restart
```

## Trouble shotting "/usr/bin/jsvc: No such file or directory"

If you meet an error message like this.

```sh
~Documents/tools/red5-server/red5: line 75: /usr/bin/jsvc: No such file or directory
```

You must install jsvc

```sh
brew install jsvc
```

If you don't have Homebrew yet. Please visit [Homebrew](https://brew.sh/) site and install Homebrew.

and then fix jsvc path in red5 file

```sh
vi red5
```

Comment and add new command like this.
```sh
# The path to Jsvc
#EXEC="/usr/bin/jsvc"
EXEC="$which jsvc"
```

## Trouble shooting "Cannot locate Java Home"

Fix java home path in red5 file.

```sh
vi red5
```

Comment JAVA_HOME in red5 file, because you already define in your .bash_profile .
```sh
# The path to the folder containing the java runtime
# JAVA_HOME="/usr/lib/jvm/default-java"
```

## Check RED5-Server
If you can read this page it means that the Red5 server installed at this site is working properly.

http://localhost:5080/

Please enjoy RED5.
