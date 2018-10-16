Source Folder: [ut-it-separation](https://github.com/fdanismaz/java/tree/master/ut-it-separation)

Tech Stack:
* Maven

## Problems Solved
* Running Unit & Integration Tests in different phases

You may want to run your unit and integration tests in different phases. If you are in a Java Maven environment, all you need to do is to use Maven Surefire Plugin with the following configuration:

```
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>${maven-surefire-plugin.version}</version>
            <configuration>
                <excludes>
                    <exclude>**/*IntegrationTest.java</exclude>
                </excludes>
            </configuration>
            <executions>
                <execution>
                    <id>integration-test</id>
                    <goals>
                        <goal>test</goal>
                    </goals>
                    <phase>integration-test</phase>
                    <configuration>
                        <skipTests>${skipIntegrationTests}</skipTests>
                        <excludes>
                            <exclude>none</exclude>
                        </excludes>
                        <includes>
                            <include>**/*IntegrationTest.java</include>
                        </includes>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

**NOTICE!** In this configuration, we defined a rule: The filename of our integration test classes should match the `...IntegrationTest.java`

With this configuration:
* `mvn verify` : Will run both unit and integration tests
* `mvn verify -DskipTests` : Will skip failsafe plugin tests - your unit tests in this case
* `mvn verify -DskipIntegrationTests` : Will skip surefire plugin tests - your integration tests in this case