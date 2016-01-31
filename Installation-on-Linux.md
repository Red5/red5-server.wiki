## Install JDK

[Linux 32-bit installation instructions](https://www.java.com/en/download/help/linux_install.xml)

[Linux 64-bit installation instructions](https://www.java.com/en/download/help/linux_x64_install.xml)

## Create directory for Red5

```sh
mkdir -p /usr/share/red5
```

## Set environment variable for Red5 

```sh
export RED5_HOME=/usr/share/red5
```

## Get the latest tarball for Red5

 * Browse to [Red5 Server Releases](https://github.com/Red5/red5-server/releases)
 * Scroll to "Latest Release"
 * Download the _tar.gz_
 * Copy to RED5_HOME
 * Expand the tarball

## Start the server

```sh
cd /usr/share/red5
./red5.sh &
```

## Stop the server

```sh
cd /usr/share/red5
./red5-shutdown.sh
```

## Configure init script

Sample script for init, may be found [here](https://gist.github.com/mondain/c30a84ba051c2c1691cf)