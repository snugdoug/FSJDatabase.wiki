# Installing FSJDatabase

## Actually installing it

Download the latest version from the repository, then open a terminal in the base directory of the project.

After that run:
```bash
mvn clean package
```

Finally go into the target directory and you should see a .jar file named something like FSJDatabase-VERSION_RELEASE (or SNAPSHOT).
Now run:
```bash
mvn install:install-file -Dfile=ReplaceMeWithFSJDatabaseJarPath.jar -DgroupId=com.snugdoug.fsjdatabase -DartifactId=fsjdatabase -Dversion=FSJDatabaseVersion -Dpackaging=jar   
```

## How to add to a project
Congrats! You now can use FSJDatabase in a project. Though to import it with maven you need to use this:

<dependency>
    <groupId>com.snugdoug.fsjdatabase</groupId>
    <artifactId>fsjdatabase</artifactId>
    <version>VERSION</version>
</dependency> 