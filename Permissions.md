Because not all the resources has same access level, Vertirest integrates a simple way to deal with routes permission.

All is done by implementing PermissionsDescriptor interface.
It has 3 permissions map:
- guestPermission: lets to deal with non registered users;
- userPermission: lets to deal with registered users;
- ownerPermission: lets to deal with the user that owns that resources (created it).

Each map needs 4 entries, one foreach REST operation, with a Boolean value that describes whenever that resources has that operation for that type of user (guest, user, owner).

```kotlin
internal class SamplePermissions : PermissionsDescriptor {
    override val guestPermission: Map<RESTPermission, Boolean>
        get() = mapOf(RESTPermission.READ to true,
                RESTPermission.CREATE to true,
                RESTPermission.DELETE to false,
                RESTPermission.UPDATE to false)

    override val userPermission: Map<RESTPermission, Boolean>
        get() = mapOf(RESTPermission.READ to true,
                RESTPermission.CREATE to true,
                RESTPermission.DELETE to false,
                RESTPermission.UPDATE to false)

    override val ownerPermission: Map<RESTPermission, Boolean>
        get() = mapOf(RESTPermission.READ to true,
                RESTPermission.CREATE to true,
                RESTPermission.DELETE to true,
                RESTPermission.UPDATE to true)
}
```

In order to associate these permission to a route, add an instance of PermissionsDescriptor implementation to route configuration.
```kotlin
vertirest.configureRoutes("weapons", SampleWeapon::class.java, permissions = SamplePermissions())
``` 