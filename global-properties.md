# Global Properties

Unlike others DHCP server, DaAPi has a unique way to select properties, that are reconized in all scopes. The "DaAPI way" is based on the concept of [scope hierarchy](scope-hierarchy.md). As a quick reminder. DaAPI allow Scopes to be organized in a tree. Scopes can have parents and childrens. Properties from parents are inheritance by child Scopes.

This ability allows to create a single root scope, with all the wished "global" properties. The pseudo resolver is used, so that this scope is always a match. As long as all other scopes are direct children or descendents of this singe root Scope, all properties are used in the child Scope.

## More than one hierarchy
This approach is maybe a  bit more complicated then just being able to set global properties. However, it is far more flexible. Based on your resolver strategy and network topology, you could have multiple "global" root Scopes. One, for instances, for private and another for business customers. 

