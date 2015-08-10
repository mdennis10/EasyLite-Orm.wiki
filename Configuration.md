###Configuration 
EasyliteOrm is design for minimal configuration so developers can get up and running very quickly. The library only requires information about the database name, its version and the package name where entity models are stored. This is defined within the application tag of the <em>AndroidManifest.xml</em> as <em>meta-data</em> tags.

#####example
```xml
<application>
    <meta-data android:name="DATABASE" android:value="app.db" />
    <meta-data android:name="VERSION" android:value="1" />
    <meta-data android:name="MODEL_PACKAGE_NAME" android:value="com.easyliteorm.model" />
</application>
```
- DATABASE           - Name of SQLite database
- VERSION            - Current database version
- MODEL_PACKAGE_NAME - Package name which contains entity classes

The DATABASE will create <em> easylite.db </em> by default and VERSION <em>1</em> will be used by default when not defined, however the MODEL_PACKAGE_NAME are required because EasyliteOrm uses this to load entity classes from classpath. The library also automatically handles upgrading of database schema once version is incremented. The framework will drop the database schema and data and recreate it when you do an upgrade
