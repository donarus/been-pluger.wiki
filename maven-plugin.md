As you might already know, you don't have to create plugins manually ([[creating plugins|creating-plugins]]) but you can use simple plugin for maven provided as a part of Pluger framework. Using this plugin creating pluger modules becomes very easy and straightforward.

Jast add the following lines to **build/plugins** section of your maven pom.xml descriptor

```xml
<build>
    <plugins>
        <plugin>
            <groupId>cz.cuni.mff.d3s.been.pluger</groupId>
            <artifactId>pluger-maven-plugin</artifactId>
            <version>YOUR_FAVORITE_VERSION</version>
            <configuration>
                <activator>fqdn.to.your.PluginActivator</activator>
            </configuration>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>pluginate</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

Don't forget to configure correct **activator** of the plugin/module.