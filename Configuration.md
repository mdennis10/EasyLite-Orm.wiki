###Configuration 
EasyliteORM is design for minimal configuration so developers can get up and running very quickly. The library only requires information about the database name, its version and the package where entity models are stored. These are defined within the application manifest file.

#####example
```xml
<application>
    <meta-data android:name="DATABASE" android:value="app.db" />
    <meta-data android:name="VERSION" android:value="1" />
    <meta-data android:name="MODEL_PACKAGE_NAME" android:value="com.easyliteorm.model" />
</application>
```
- DATABASE           - Name of SQLite database.[NOT REQUIRED]
- VERSION            - Current database version.[NOT REQUIRED]
- MODEL_PACKAGE_NAME - Package name which contains entity classes.[REQUIRED]

The library will automatically create a databasse name <em> easylite.db </em> by default if none is supplied. It will also assume that the database version is <em>1</em> if none is supplied, however the MODEL_PACKAGE_NAME is required because EasyliteORM uses this information to load entity classes from the application classpath. The library also automatically handles upgrading of database schema once database version is incremented. It will drop the database schema along with associated data then recreate it when database is upgraded.
