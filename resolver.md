# Resolvers 

Resolvers plays a vital role in the assignment of addresses wihtin DaAPI. Each scope has a resolver with the purpose of determinating if an incoming packet should be handled by this particular scope.

> The final result is not only based on the resolver, but also on the [Scope Hierarchy](scope-hierarchy.md) 

A resolver is of a certain type. The available types are described [here](implemented-resolvers.md). Two Scopes can have the same resolver type but different values for the resolver properties. The [client DUID resolver](implemented-resolvers.md#client-duid))l,for instance, has implemented the logic to check if the client identifier option of an incoming packet has the same value as the configured one. Because a DUID should be  - per definition - unique , there can be a lot of DUID resolver instances, each of them with a unique property value. 

## Resolver properties

The selected resolvers determinates the possible properties. Very few, like the pseudo resolver, don't have properties at all. When a resolver is configured for a scope, an instance of this type with the selected values is created and attached to the scope. The instance with the assinged properties is in this documentation referred as »Resolver«. 

Each resolver property has a type too. A property can be an IPv6 address, a numeric value, a text or a lot of other types. The DaAPI web application checks, if a certain value for a resolver property is valid. This validation doens't allow you to submit the request.

## Resolvers, Resolvers, Resolvers

The underlying concept of resolvers in DaAPI are very powerful. Yet, we have developed only a few of them. During the next release, we plan to add a plenty of more resolvers. Besides, we want to introduce logical resolvers like AND: an AND resolvers resolves to true, when all inherient resolvers are valid. 