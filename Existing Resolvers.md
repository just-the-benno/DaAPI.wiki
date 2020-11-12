# Overview of implemented resolvers

In this section, we are introducing the different resolvers, already implemented in DaAPI. Besides, you can [request](Requesting-resolvers) or [implement](Create-your-own-resolver) your resolver.

## Pseudo resolver
The **pseudo resolver** is used to build *abstract* scope. Such a scope is an element in the [Scope hierarchy](Scope-hierarchy) that should assign addresses. The pseudo resolver is a match regardless the specific packet. However, such a match doesn't increase the depth counter.

## Relay agent resolver
The **relay agent resolver** examines the source address of an incoming packet. If this address has the same value, as the value configured for this resolver, the packet is considered a match, otherwise not. 

This resolver can be used, if there is no need to distingush between different customer or customer access port and only one relay agent is used per subnet. 

## Relay agent subnet resolver
The **relay agent subnet resolver** examines the source address of an incoming packet. If this address is within the subnet configured for this resolver, the packet is considered a match, otherwise not.

This resolver can be used, if there is no need to distingush between different customer or customer access port and there is more than one relay agent active per network segment.

## Peer address resolver
The **peer address resolver** checks if the peer address in **any** relay message has the same address as the one configured for this resolver.

When a relay agent received a DHCP message and relay this message to a server (or another relay agent), it needs to remeber the link local addresss of the client, to sent an answer back. Relay agent should operate in a stateless manner, hence, the only vital option to save this information is to embed it into the packet. That is the purpose of the [peer-address field](https://tools.ietf.org/html/rfc8415#section-19.1).

The link local address of a client is derivated by its MAC address of the interface, requesting an address. Unlike a DUID which should be unique per device, a device can have mulitple, different link local address. So, this resolver can be used for assignen address based on an interface, requesting an address.

> This resolver has a public setable property "Is unique". If this option is set to true, which is recommaned, the peer address is considered as a unique value. So, if two clients (different DUIDs) have the same peer address from a resolver perspective, this client are considered the same. This is only applies when the [reuse address](Scope-properties#Reuse-address-if-possible) is set to true. 

## Client DUID resolver
The **client DUID resolver** checks if a client, specified with a DUID is the source of a message. If so, the packet is a match, otherwise not.

This resolver can be used, if a single device should always receive the same address. You can think about it as a "reservation" often used in DHCPv4 server software.

## Remote identifier enterprise number resolver
The ***Remote identifier enterprise number resolver* examines the [remote identifier option](https://tools.ietf.org/html/rfc4649) of an incoming relayed message. If the enterprise number in this option has the same value as the one configured for this scope, the packet is a match. 

This resolver can be used, if there is no need to distingush between different customer or customer access port. But there are relay agent from different vendors in use.

## Milegate resolver
The **milegate** resolver is a vendor specific resolver. It can be used if [Milegate](https://www.dzsi.de/en/optical_msan) devices are used for fiber access. 

This devices allows you to enter any alphanumeric character sequence to a port of interface. This value is injected as value into [remote identifier option field remote id](https://tools.ietf.org/html/rfc4649#section-3).

 This resolver offersthe capabilities to ignore upper and lower case. As a default, case sensitiviy is off. However, you can explicit force a match to be case sensitive by enabling this option.

## Simple Zyxel IES resolver

The **simple Zyxel IES resolver** is a vendor specific resolver. It can be used, if [Zyxel IES50xx](https://service-provider.zyxel.com/apac/en/products/msansdslams/central-msans) or [Zyxel IES60xx](https://service-provider.zyxel.com/apac/en/products/msansdslams/central-msans) devices are used for fiber access.

The resolver is called "simple" because it assumes that the format of the [remote identifier option](https://tools.ietf.org/html/rfc4649) and [Interface Id option](https://tools.ietf.org/html/rfc8415#section-21.18) is precislty set as in the listing below

```
dhcp l2agent vlan <zzz> ldra
dhcp l2agent opt37-remote-id vlan <zzz> option-info "%dmac3"
dhcp l2agent opt18-interface-id vlan <zzz> option-info "%slotid/%pid"
```

An esay way to receive the device MAC address is the 

```
show system-information
```
