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
```xml
<dependency>
    <groupId>com.snugdoug.fsjdatabase</groupId>
    <artifactId>fsjdatabase</artifactId>
    <version>VERSION</version>
</dependency>
```

## Dependencies required
Dependencies in FSJDatabase:

* slf4j-api
* slf4j-simple
* reflections
* google guava

Dependency copy and paste:
```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>2.0.17</version>
</dependency>

<dependency>
    <groupId>org.reflections</groupId>
    <artifactId>reflections</artifactId>
    <version>0.10</version>
</dependency>

<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>33.6.0-jre</version>
    <scope>compile</scope>
</dependency>



<!--> RECOMMENDED, this removes the warning from the console about NOP. If you want to configure a properties file for slf4j, use something like reload4j (new version) <!-->
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-simple</artifactId>
    <version>2.0.17</version>
</dependency>
```