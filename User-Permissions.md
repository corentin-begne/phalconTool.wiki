The permissions are managed by PermissionType and UserPermission tables.  
ACL are managed by the [SecurityPlugin](http://corentin-begne.github.io/phalconTool/docs/SecurityPlugin.html), don't forget to add controller/actions inside to allow access from User according to their permissions.

<div align="center">
	![Schema UserPermission](img/schemaUserPermission.png "Schema UserPermission")
</div>