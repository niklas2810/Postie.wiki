# Setting up a private instance of Postie

In order to set up a private instance of the bot, you will only need to do a few things.

1. Build to bot
2. Start the bot
3. Setup the bot

# 1.: Build the bot

As you can see, only the source code is published on GitHub. That means that you will need to build the .jar File by yourself. The build.gradle file is already included, so if you have Gradle installed you can simply run `gradle build`.

### Download the source code

Just download the source code of the project. You can do that on the upper right (`Clone or download` -> `Download ZIP`).
Simply unpack the ZIP archive, and there you go. 

### Run the Gradle script

Now you will need to run the `Gradle` script, do that by installing [Gradle](https://gradle.org/) manually or by using an IDE, e.g. [IntelliJ](https://www.jetbrains.com/idea/). As already described, run `gradle build`.

### Getting the JAR

If you are not familiar with Gradle, you may not find the JAR. It's under `build -> libs`. The file you want to run the bot is the `...-withDependencies.jar` file.

## Alternative: Download a release

If you don't want to build Postie on your own, you can simply download the latest [release version](https://github.com/Chromecube/Postie/releases).

# 2.: Start the Jar

Now copy your .jar-File to wherever you want, e.g. on a server (if you did not build it there). You can simply start it, if you have `Java` installed, by using `java -jar <file name>`. If some problems occur, please make sure that the directory permissions were set up correctly.

# 3.: Setting up Postie

When you start Postie for the first time, you will have to enter an `API-Token`. That's something to identify the bot at Discord, something like a username and password for your account. You can generate one [here](https://discordapp.com/developers/applications/me). You have to click `create bot user`, and then copy the token from there.

## Now you are ready to use your bot! You can invite the bot using a link shown in the console (or the logs).