## Maven

First, add the SWM repository to your pom.xml:
```xml
<repositories>
    ...
    <repository>
        <id>swm-repo</id>
        <url>https://repo.glaremasters.me/repository/concuncan/</url>
    </repository>
<repositories>
```

Then, add the API as a dependency:
```xml
<dependencies>
    ...
    <dependency>
        <groupId>com.grinderwolf</groupId>
        <artifactId>slimeworldmanager-api</artifactId>
        <version>INSERT LATEST VERSION HERE</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```