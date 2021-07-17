1. Download and install Java 8 JDK. You have a few different options:
    * [Oracle JDK](https://www.oracle.com/uk/java/technologies/javase/javase-jdk8-downloads.html)
    * [Adopt OpenJDK](https://adoptopenjdk.net/)
    * [Amazon Corretto](https://docs.aws.amazon.com/corretto/latest/corretto-8-ug/downloads-list.html)
2. Set your JAVA_HOME variable to this new JDK home.
3. Download the forge MDK [Click "Src" here](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.7.10.html)
4. Extract this zip into a suitable folder. Next, you need the source of Flansmod. You can do this by going to the main page and clicking "Code" and then "Download Zip". If you're familiar with using git, you can also do a git clone.
5. Drag the contents of the flansmod source zip onto your forge folder, overwriting wherever the file already exists.
6. Open up a command prompt, and run the commands: (use bash gradlew on unix, and ./gradlew on windows, I think?)
`bash gradlew setupDecompWorkspace`
`bash gradlew eclipse`
`bash gradlew build`

You should now be able to connect to eclipse or another IDE.

`bash gradlew build` produces a build in the build/output directory
`bash gradlew runclient` runs a client, and `bash gradlew runserver` runs a server.

If you need any assistance, or you'd like to correct an error in this guide, please creae an issue, and we'll respond as soon as we can.