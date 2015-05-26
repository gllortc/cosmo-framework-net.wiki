Cosmo Data Services implements an unified data access layer to simplify developing with multiples data sources.

### Configuration

```
<!-- DATA SERVICES -->
   <data-services default="workspace-[%MACHINENAME%]">

      <connection id="workspace-lluna" driver="Cosmo.Data.Connection.Impl.SqlServerDataSourceImpl">
         <param key="db.server" value="LLUNA\SQLEXPRESS" />
         <param key="db.schema" value="RWM30" />
         <param key="db.login" value="sa" />
         <param key="db.password" value="xxxxx" />
      </connection>

      <connection id="workspace-pcegov12" driver="Cosmo.Data.Connection.Impl.SqlServerDataSourceImpl">
         <param key="db.server" value="PCEGOV12\SQLEXPRESS" />
         <param key="db.schema" value="RWM30" />
         <param key="db.login" value="sa" />
         <param key="db.password" value="xxxxx" />
      </connection>

      <data-lists>
         <data-list id="gender" driver="Cosmo.Data.Lists.Impl.StaticDataListImpl">
            <param key="default.value" value="0" />
            <param key="0" value="Masculino" />
            <param key="1" value="Femenino" />
            <param key="2" value="Empresa" />
         </data-list>
         <data-list id="country" driver="Cosmo.Data.Lists.Impl.SqlDataListImpl">
            <param key="default.value" value="200" />
            <param key="connection" value="workspace-[%MACHINENAME%]" />
            <param key="sql" value="SELECT countryid, countryname FROM country ORDER BY countryname Asc" />
            <param key="cache" value="1" />
         </data-list>
      </data-lists>

   </data-services>
```
### Namespace
```
Cosmo.Data.Connection
``` 
 


