Cosmo provide both authentication and authorization mechanisms to control the application access by the users (or other processes).

* [[Authetication]]
* [[Authorization]]

### Security Modules
The security service is a modular service (like all other Cosmo services). It means that Cosmo support multiple security mechanisms like database, SO native, LDAP, oAuth...

To develop a security module you must implement the abstract class ```Cosmo.Security.Auth.IAuthenticationModule```.

At this moment Cosmo provide a security provides based on accounts stored in **SQL Server** database. The module is implemented in class ```Cosmo.Security.Auth.Impl.SqlServerAuthenticationImpl```.


### Configuration