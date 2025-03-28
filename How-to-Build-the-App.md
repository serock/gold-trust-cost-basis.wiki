# How to Build the App
The following software should be installed before attempting to build the `gold-trust-cost-basis` app:

* [Git](https://git-scm.com/downloads)
* A build of OpenJDK 17 or higher, such as [Eclipse Temurin 17](https://adoptium.net/temurin/releases/?version=17) or [Amazon Corretto 17](https://aws.amazon.com/corretto/)
* [LibreOffice](https://www.libreoffice.org/download/download-libreoffice/) (24.8.x is recommended)
* [Apache Maven](https://maven.apache.org/)

If you do not want to install Git, you can [download a ZIP](https://github.com/serock/gold-trust-cost-basis/archive/refs/heads/main.zip) of the source code instead.
However, using Git will make it easier to keep your copy of the source code up to date, via the `git pull` command.

## Download the Source Code
Use Git to download the source code:

```Shell
git clone https://github.com/serock/gold-trust-cost-basis.git
```

## Build the App
Use Maven to build and package the app into a JAR file:

```Shell
cd gold-trust-cost-basis
mvn clean package
```

If the build is successful, Maven displays the following message:

```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

and the `gold-trust-cost-basis` JAR is in the `target` subdirectory.

## Create a Distributable Archive (optional)
A distributable archive is an archive file, like a `.zip` or `.tar.gz` file, that contains all of the JARs needed to run the app.
After a successful build, use Maven to create the archive:

```
mvn assembly:single
```

If Maven was successful, the archive is in the `target` subdirectory.

## Cross-Packaging
The instructions above assume that the app will be run on the same platform on which it was built.
It is possible to build the app to run on one platform while building it on a different platform.

Within the `pom.xml`, there are four profiles defined for cross-packaging:

* `for-debian` (LibreOffice is installed under `/usr/lib`, on Debian, Ubuntu, etc.)
* `for-linux` (LibreOffice is installed under `/usr/lib64`, on Fedora, openSUSE, etc.)
* `for-macos`
* `for-windows`

One of the four profiles should be added to the `mvn` commands.
For example, a distributable archive for Windows can be created on Linux with the following commands:

```
mvn -P for-windows clean package
mvn -P for-windows assembly:single
```
## Troubleshooting
If the build failed with messages like

```
[ERROR] Failed to execute goal on project gold-trust-cost-basis: Could not resolve dependencies for project com.github.serock:gold-trust-cost-basis:jar:2024.0.0-SNAPSHOT
[ERROR] dependency: org.libreoffice:libreoffice:jar:24.8.4 (system)
[ERROR]     Could not find artifact org.libreoffice:libreoffice:jar:24.8.4 at specified path
```

verify that the LibreOffice installation has a `libreoffice.jar` file.
The issue could be that LibreOffice is installed in a different location or that the LibreOffice UNO runtime environment was not installed as part of the LibreOffice installation and needs to be installed separately.

The `pom.xml` file uses two properties for locating the `libreoffice.jar` file:

* `libreoffice.jar.path` - the absolute path of the `libreoffice.jar` file; used during build-time.
* `libreoffice.jar.url` - the absolute `file` URL of the `libreoffice.jar` file; used in the run-time class path.

The `pom.xml` file sets the `libreoffice.jar.path` property, depending on the LibreOffice installation location, to one of the following values:

| Build-Time Operating System | libreoffice.jar.path |
| --- | :--- |
| Linux | `/usr/lib/libreoffice/program/classes/libreoffice.jar` |
| Linux | `/usr/lib64/libreoffice/program/classes/libreoffice.jar` |
| MacOS | `/Applications/LibreOffice.app/Contents/Resources/java/libreoffice.jar` |
| Windows | `C:/Program Files/LibreOffice/program/classes/libreoffice.jar` |

The `pom.xml` file sets the `libreoffice.jar.url` property to one of the following values:

| Run-Time Operating System | libreoffice.jar.url |
| --- | :--- |
| Linux | `file:///usr/lib/libreoffice/program/classes/libreoffice.jar` |
| Linux | `file:///usr/lib64/libreoffice/program/classes/libreoffice.jar` |
| MacOS | `file:///Applications/LibreOffice.app/Contents/Resources/java/libreoffice.jar` |
| Windows | `file:///C:/Program%20Files/LibreOffice/program/classes/libreoffice.jar` |

Note that the value of the `libreoffice.jar.url` property must not have any spaces.

To fix the build error, locate the `libreoffice.jar` in the LibreOffice installation and override the properties by changing the Maven command to:

```Shell
mvn -Dlibreoffice.jar.path=<absolute-path-to-libreoffice.jar> -Dlibreoffice.jar.url=<absolute-url-to-libreoffice.jar> clean package
```
