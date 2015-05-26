Cosmo Data Services implements an unified data access layer to simplify developing with multiples data sources.

### Configuration

In this section of ```cosmo.config.xml``` you define all the connections that the application use:

```
<!-- DATA SERVICES -->
<data-services default="my-app-db">

  <connection id="my-app-db" driver="Cosmo.Data.Connection.Impl.SqlServerDataSourceImpl">
    <param key="db.server" value="SQLEXPRESS" />
    <param key="db.schema" value="APP_DATA" />
    <param key="db.login" value="sa" />
    <param key="db.password" value="xxxxx" />
  </connection>

  <connection id="corp-data" driver="Cosmo.Data.Connection.Impl.SqlServerDataSourceImpl">
    <param key="db.server" value="ACME_SQLSRV" />
    <param key="db.schema" value="ACME_DATA" />
    <param key="db.login" value="sa" />
    <param key="db.password" value="xxxxx" />
  </connection>

</data-services>
```

### Namespace
```
Cosmo.Data.Connection
``` 
 


