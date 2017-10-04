## Maven
Installing Maven is a simple and straight-forward installation, just like any other application. See [Apache's tutorial](https://maven.apache.org/install.html) installation details.
Once you have Maven installed, make sure that it is working. Open any command prompt/terminal and run the command `mvn`. This will most likely give you glorified `BUILD FAILURE`s or `BUILD ERROR`s.

***

## Installing Dependencies and the Local Repository
Once Maven is installed and working, you can now move onto dependencies, which is why we use Maven.
Currently there are 3 dependencies and only 1 is provided by Maven, and the other 2 aren't. But, we can still use these, we'll just download the jars.
If you haven't already cloned the PixelyEngine repository into a local directory, do so. You can do it with the following command:

`git clone https://github.com/LakkieGaming/PixelyEngine.git`

_Note: make sure you're in a directory with enough space and that you'll easily remember to find it in when installing this._

Once you've cloned the PixelyEngine repository, you need to now navigate to the `libs` folder. This should contain 3 `.jar` files and 3 folders. Now that you're in the repository, you just need to install the jars into your local repository(Basically, this means that you want Maven to recognize SimpleSerialization.jar and NashornLib-1.9.4-1.8.77-1.2.2.6.jar). You can do that by running the following 2 commands, hopefully with no errors.

`mvn install:install-file -Dfile=SimpleSerialization.jar -DgroupId=custom.simple-serial -DartifactId=simple-serial -Dversion=1 -Dpackaging=jar`

`mvn install:install-file -Dfile=NashornLib-1.9.4-1.8.77-1.2.2.6.jar -DgroupId=custom.nashorn -DartifactId=nashorn -Dversion=1 -Dpackaging=jar`

I won't try to explain this as it's a pretty simple command if you break it down.

**Congratulations!** You now have Maven and your required dependencies to install it! The next step is to build it.

## Building
The last step is to build it, which is probably the easiest part.

Simply navigate to the PixelyEngine root folder(with the pom.xml and src folder), and then run:

`mvn compile package`

This is basically telling maven to compile all your classes, and then packaging them into a jar. The `pom.xml` will provide the rest of the information. If you've had enough perserverence, you should have a folder called `target` and in there should be your jar, with your version!

## Changing the version
This part is pretty simple. Go into the `pom.xml` file and look at the line that says:

`<version>1.0-ALPHA</version>`

Here you can enter your new version name and re-run the `mvn compile package` command in the PixelyEngine(project) root directory and you will have a new jar with that version attached to it.

_Note: this is not _`<modelVersion>`_._