# Installing FSJDatabase

## Actually installing it

Download the latest version from the repository, then open a terminal in the base directory of the project.

After that run:
```bash
mvn clean package
```

Now, still in the base directory run this to install it by **POM**:
```bash
mvn install -DskipTests
```
The reason I skip tests is as the testing DB isn't there.

## How to add to a project
Congrats! You now can use FSJDatabase in a project. Though to import it with maven you need to use this:
```xml
<dependency>
    <groupId>com.snugdoug.fsjdatabase</groupId>
    <artifactId>FSJDatabase</artifactId>
    <version>VERSION</version>
</dependency>
```

## Dependencies required
Dependencies in FSJDatabase:

* reflections
* google guava
* jline (CLI)

Dependency copy and paste:
```xml
<dependency>
        <groupId>org.reflections</groupId>
        <artifactId>reflections</artifactId>
        <version>0.10.2</version>
            <scope>compile</scope>
        </dependency>

        <!-- Source: https://mvnrepository.com/artifact/com.google.guava/guava -->
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>33.6.0-jre</version>
            <scope>compile</scope>
        </dependency>
        <!-- Source: https://mvnrepository.com/artifact/org.jline/jline -->
        <dependency>
            <groupId>org.jline</groupId>
            <artifactId>jline</artifactId>
            <version>4.0.14</version>
            <scope>compile</scope>
        </dependency>
```