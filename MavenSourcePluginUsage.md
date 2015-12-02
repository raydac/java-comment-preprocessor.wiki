Sometime you need to use [maven-source-plugin](https://maven.apache.org/plugins/maven-source-plugin/) to collect your sources. The Maven source plugin has pair goals for such action:
- ___jar___ - is used to bundle the main sources of the project into a jar archive, __it is enforcing full build cycle__ and sources will be regenerated
- ___jar-no-fork___ - is similar to ___jar___ but __does not fork the build lifecycle__  

so, if you use maven-source-plugin with jcp (plugin), then if you start the __jar__ goal then the source plugin will restart build process and there will be double preprocessing of sources and inside of result package __you will get preprocessed sources__, if you start __jar-no-fork__ goal then non-preprocessed sources will be presented in the result archive

__WARNING!__ As minimum in Maven 3.0.5, plugin order matters! Behaviour described above I can get only if preprocessing plugin described __AFTER__ maven-source-plugin! If maven-source-plugin described after preprocessor then `jar-no-fork` also packs preprocessed sources!

```
 <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-source-plugin</artifactId>
        <version>2.4</version>
        <executions>
          <execution>
            <id>attach-sources-no-fork</id>
            <configuration>
              <forceCreation>true</forceCreation>
            </configuration>
            <inherited>true</inherited>
            <phase>generate-sources</phase>
            <goals>
              <goal>jar-no-fork</goal>
              <!--<goal>jar</goal>-->
            </goals>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>com.igormaznitsa</groupId>
        <artifactId>jcp</artifactId>
        <executions>
          <execution>
            <id>preprocessSources</id>
            <phase>generate-sources</phase>
            <goals>
              <goal>preprocess</goal>
            </goals>
          </execution>
        </executions>
      </plugin>      
    </plugins>
  </build>
```