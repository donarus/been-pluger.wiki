TODO..
```json
{
  "name" : "Sample plugin",
  "description" : "This is just description of sample plugin",
  "groupId" : "com.example.sampleplugin",
  "artifactId" : "sample-plugin-1",
  "version" : "1.2.3",
  "activator" : "com.example.sampleplugin.PluginActivator",
  "dependencies" : [
    {
      "groupId" : "com.example.sampledependency",
      "artifactId" : "sampledependency-1",
      "version" : "1.2.3",
      "scope" : "required"
    },
    {
      "groupId" : "com.example.sampledependency",
      "artifactId" : "sampledependency-2",
      "version" : "1.2.3",
      "scope" : "optional"
    }
  ],
  "pluginDependencies" : [
    {
      "groupId" : "com.example.sampleplugin",
      "artifactId" : "sample-plugin-2",
      "version" : "1.2.3",
      "scope" : "required"
    },
    {
      "groupId" : "com.example.sampleplugin",
      "artifactId" : "sample-plugin-3",
      "version" : "1.2.3",
      "scope" : "optional"
    }
  ]
}
```