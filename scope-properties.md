# Deep dive into the Scope properties

A Scope has a lot of different properties that can be configured. This page explore and explain all of this options in detail.

> The web application of DaAPI has a built-in reminder, what the properties means. It is indified by the question mark, next to a property.
> 
> ![the property helper gives a brief overview](images/scope-property-proterty-helper.png) 

## Name
Each Scope needs a name. Altought, the name haven't to be unqiue, it is recommandation. The name is displayed in the overview, in logs and other views. You need to enter at least 3 characters.

## Description
Description is an optional field, that should help to give the Scope further context. It is only displayed in the details.

## Has Parent and Parent
Each Scope can have one parent. If the property, "has parent" is selected, a parent needs to be selected, too. The address range of the child scope, needs to fit the range of the parent. It is possible to have the same boundaries of parent and child. Besides, the address also other properties like valid and preferred lifetime needs to be suitiable in the parent range.

> Currently, the only way to build the parent and children relation, is to set the parent property of the child. There is no way, to assign children to a Scope the other way around. 

## Start
Each Scope has a start address. If a parent is selected, it can be the same as of the parent. The start address, hasn't to be the actual start of a network (without network mask there is no way to detect it), it can be any address. The start address, together with the end adresses, marks the range of valid addresses, that can be assigned to devices. 

## End
Each scope has an end address. If a parent is selected, it can be the same as of the parent. The end address, hasn't to be the actual end of a network (without network mask there is no way to detect it), it can be any address.

## Single-address Scopes
This is not a property, that you can choose in the web application. It is a consequence of having the same address for start and end of a Scope. This scenerio, creates exactly one possible address to use.

This feature is useful for circumstances where one device (or client) should always have the same address. 


## Excluded addresses
Excluded addresses can be configured, to be not choosen within the address selection process of a scope. You can exclude as many addresses as you like. Each address needs to be unique and within the range of end and start.


If the parent Scope excluded addresses that are in the range of the child scopes, this addresses are excluded as well.

## Delegate Prefixes
If this option is enabled the scope will not only assign a single address, but also a prefix, if the client is requesting it. Enabling this options, open to possiblity to configure the [prefix delegation](prefix-delegation.md) feature.

## Prefix related properties

### Prefix
In this field you can enter, the entire prefix that should be used for prefix delegation. The perfix needs to be a subnet start address. Any valid IPv6 prefix, can be entered.

### Prefix length
This is the subnet mask length, of the prefix network

### Length of assigned prefixes
This is the length, of assigned prefixes to clients. The difference between the prefix length and this fields is the number of possible prefixes within in the Scope. 

If you have a /48 network reserved for prefix delegation, you can have one /48 network, or two /49 network, or four /50 networks and so on. If you want to slice this /48 into /56 networks, you can have 2^  (56-48) = 256 prefixes.

> single-prefix Scope
>
> Similar to a single address Scope, it is possible to have only one available prefix per scope, if the prefix length has the same value as the assigned prefix length. This scenario can be used, if you want to assign the same prefix to the same customer

## Preferred lifetime
Until this time ends, the client can safely use the assigned addresses for any purpose. Has the timer expired, the client should use the address for new connections. See section [5.5.4 of RFC 4862](https://tools.ietf.org/html/rfc4862#section-5.5.4)


## Valid lifetime
As long has this timer hasn't expired, the devices can use the assigned prefix. As soon as the timer expired, the device MUST not use the address further. See section [5.5.4 of RFC 4862](https://tools.ietf.org/html/rfc4862#section-5.5.4)

## T1
After this timer has ended, the DHCPv6 clients going into the RENEWING state and try to contact the same server to extend their lease. This value needs to be smaller than the preferred lifetime. 

DaAPI uses a scale, instead of a timer. A scale value of 0.5 means, that this timer will expired at half of the time of preferred lifetime.


## T2
After this timer has ended, the DHCPv6 clients going into the REBINDING state and try to contact any server to extend their lease. This value needs to be smaller than the preferred lifetime. 

DaAPI uses a scale, instead of a timer. A scale value of 0.8 means, that this timer will expired at 80 percent of preferred lifetime.

## Support direct unicast
If this option is enabled, the Unicast Option is attached to each response. The global unicast address of the receiving interface is used as the option value. If the client support this option DHCPv6 messages are not sent via multicast but instead via unicast to the DHCPv6 server directly. 

> This behaviour may bypass relay agents, hence, missing them to insert their options, which could affect the lease extention process.

## Accept declines
If this option is enabled, DaAPI accepts DHCPv6 DECLINE messages and banning the specified address from being assigned to other clients for a limited time interval. DEClINE message should be sent by the client, to indicate that the suggested address is already in use (DAD). However, DECLINE message can also be used by malicious clients to provoke address exhaustion.

## Accept informs
If this option is enabled, the Unicast Option is attached to each response. The global unicast address of the receiving interface is used as the option value. If the client support this option DHCPv6 messages are not sent via multicast but instead via unicast to the DHCPv6 server directly. This behaviour may bypass relay agents, hence, missing them to insert their options.

## Rapit Commit enabled
Rapid Commit is a DHCPv6 option when enabled by the client and activated with this option, forcing the server to respond to a SOLICIT with a REPLY instead of an ADVERTISE message. This option can be safely used if there is only one DHCPv6 server responsible for a single network.

## Reuse address if possible
This option influence the behaviour of the scope regarding the extensions of a lease. If this option is enabled and the client sends a RENEW/REBIND messages, the lease is extended. If this option is disabled, a new lease will be created and a new address assigned to the client. Moreover, if the resolver has a unique value like Interface Identifier Option, this option is enabled, and a different client (different DUID) is sending a SOLICIT/RENEW/REBIND a new lease is created but using the same address as the previous one. 

### Reuse of address: known client

The client has sent a SOLICIT before. This SOLICIT message created a lease in the corresponding Scope. The client is now sending a RENEW message.

#### Reuse of address is false
If the scope hasn't enabled the "reuse of address" property, the current lease will be canceled, because it is not longer valid. At the same time, a new lease is generated and a response with the new address is sent back to the client 

#### Reuse of address is true
If the "reuse of address" property is enabled, the current lease will be extended. That means, that the expected end date of the lease will be set to the current time + preferred lifetime. The response, containing the same address is sent back to the client 

### Reuse of address: known Resolver, but unknown client

A client has sent a SOLICIT before. This SOLICIT message created a lease in the corresponding Scope. The scope has a resolver, like a LDRA agent specific resolver. That means, in an ISP network, the connected port is known. However, a new client - different DUID - but with the exactly same unique resolver value is sending a SOLICIT or RENEW message.  

#### Reuse of address is false
The client is unkown, because a different DUID is used. So, a new lease will be generated. If there is no address left, like in a single-address Scope, an error message in case of an RENEW is sent back.

#### Reuse of address is true
The scope found a lease based on the unique resolver identifier value. This lease belongs to a different client. However, because reuse is enabled, the old lease is canceled and a new lease, but with the same address, is generated. The response, containing the same address is sent back to the client 

## Address allocation strategy
If a pool or prefix have multiple addresses which are free to use, there are two possibilities on how to assign those. If RANDOM is selected, the address will be randomly assigned. If NEXT is selected, the given address will be the next free possible. RANDOM is the recommended action.

## Options
Options are passed into DHCP REPLY (or ADVERTISE) to indicate additional values like DNS or NTP server. Options are inheritance by the parent scope but can either be deleted or set to a different value by the child scope.

## Resolver
A resolver needs to be choosen for every Scope. A resolver make the decission if an incoming packet is a match for a scope. Resolvers are explained at [this page](resolver.md). 

