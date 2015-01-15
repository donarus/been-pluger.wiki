TODO..

Plugin is a zip file with '**\*.plugin**' extension with the following structure:
```
sample-plugin.plugin
|    sample-plugin-1.2.3.jar
|    plugin-descriptor.json
└─── lib
     └─── com
          └─── example
               └─── sampledependency
                    ├─── sampledependency-1
                    |    └─── 1.2.3
                    |         |    sampledependency-1-1.2.3.jar
                    |
                    └─── sampledependency-2
                         └─── 1.2.3
                              |    sampledependency-2-1.2.3.jar
```
**NOTE:** *plugin dependencies are not supported yet*


```json
{
  "name" : "Sample plugin",
  "description" : "This is just description of sample plugin",
  "groupId" : "com.example.sampleplugin",
  "artifactId" : "sample-plugin",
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
  /* Plugin dependencies are not supported yet !!! */
  /**/ "pluginDependencies" : [
  /**/     {
  /**/       "groupId" : "com.example.sampleplugin",
  /**/       "artifactId" : "sample-plugin-2",
  /**/       "version" : "1.2.3",
  /**/       "scope" : "required"
  /**/     },
  /**/     {
  /**/       "groupId" : "com.example.sampleplugin",
  /**/       "artifactId" : "sample-plugin-3",
  /**/       "version" : "1.2.3",
  /**/       "scope" : "optional"
  /**/     }
  /**/   ]
  /**/ 
}
```