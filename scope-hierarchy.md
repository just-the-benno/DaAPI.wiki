# Scope hierarchy

## A typical scenario

To understand the movitation behind scope hierarchy, let's explore a scenario. 

> In this entire scenrios, we use IPv6 addresses from the 3000:: address range. Even this addresses aren't assigned yet, we use them to savely avoid any conflict with the fictional examples and addresses really assigned.
>
> DaAPI doesn't check the scope of an IPv6 addresses. So, you can use this example for testing.

![the scenario: three core sites with different](images/scope-hierarchy-network-toplogy.png)

A registar assinged a company, called »**ISP A**«, the 3000:1100::/24 block. Simplified, the ISP A has a core network with three facilities and a couple of smaller network segements connected to each core facility. In addition, we assume that in each network segement, there are two types of customers: private customers and businesses. Each of this customer types, using a seperated VLAN. 

> This example can be applied to companies as well. Instaed of customer, you may refeerer to device, server or clients. Private customers can be generel devices and business customers can be seen as servers or printers.  

For the sake of simplicity we just looking at the network segements connected to »**core facility 2**«. We can see, that 5 different VLANs are connected to this site. Let's assume the purple ones (VLAN 2, 20 and 200) are private customers and the orange ones (VLAN 3 and 30) are business customers. 

In a first step, the **IPS A** breaks the 3000:1100::/24 network down into 4 /26 networks. The first is "reserved" for further usage, the other three are used for the three core facilities.

| IPv6 network  | Usage          |
| ------------- |-------------:|
| 3000:1100::/26 | reserved |
| 3000:1140::/26 | core facility **1**      |   
| 3000:1180::/26 | core facility **2**      |  
| 3000:11C0::/26 | core facility **3**      |  

As mentioned before, we are focusing on the second core facility. The second core facility administrator decides to split the address block into /36 networks. 

| IPv6 network  | Usage          |
| ------------- | -------------:|
| 3000:1180::/36  | devices networks |
| 3000:1181::/36 | first network       |
| 3000:1182::/36 | second network     |
|  ...       |        
| 3000:11BF::/36 | 64th network     |  

The usage of the first block is labeld with "device networks". This address space is used to communicate with the customer CPE devices. It is splitted into /64 networks and the first five are used for the different VLANs.

| IPv6 network  | Usage          |
| ------------- | -------------:|
| 3000:1180:0:2::/64  | device network for VLAN **2** |
| 3000:1180:0:3::/64  | device network for VLAN **3** |
| 3000:1180:0:20::/64  | device network for VLAN **20** |
| 3000:1180:0:30::/64  | device network for VLAN **30** |

The second /36 block is split into /56 networks, that are assinged to customers in VLAN **2**. The thrid block is split into /48 network for business customers in VLAN **3** and so on. So, we could end up as displayed in the picture below. 

> Why customers don't only get an address but also a network is explained in the article about [prefix delegation](prefix-delegation.md). 

![the scenario: three core sites with different](images/scope-hierarchy-address-example.png)

## A Scope hierarchy to mirrow the address tree

The scenario highlights that we use a kind of network address tree to split a network into smaller parts. Hence, the image below represent the same information as the adress table before.

This network address tree is the inspiration for the Scope hierarchy, because it models the same approach: Splitting a network into subnets, where each subnet has a parent network. So, we can swap the adress range in the image above with actual names. The result is the next image.

![the scenario: three core sites with different](images/scope-hierarchy-addresses-as-tree.png)

Each Scope in DaAPI needs an adress range and can have a parent Scope. When a parent is selected, the scope address range needs to be in the range of the parent. Enforcing this rule, we can be sure, that we mirrow the address tree.

## The inheriantance schema provided by the Scope hierarchy 

In addition to the address tree, the Scope hierarchy has a mechanismen for inherientence. All options (DNS server) or behavioural properties are used from parent values, as long as the child Scope configuration hasn't set values explicitly. The next images shows the create/edit page of the Scope »**network segment A VLAN 2**« and the Scope detail page of the same Scope.  

![view of the inheritance](images/scope-hierarchy-inheritance.png)

As the example showed, this approach is very flexible. More generell properties like DNS server, can be set by Scopes, which are higher in the hiearchy. Properties like T1 can be set on a more detailed level. The same is true, if properties need to be changed. Instaed of modifing the DNS server of hundreds of Scopes, there is only one Scope, that needs to be changed.

Once, a child scope has overriden any parent property, changes of the parent property are not reflected anymore. The inherietance is broken. Yet, it can be easiliy restored by enabling it explicitly again. 

## The Scope selection processs  

DaAPI uses [Resolvers](resolver.md) to decided what Scope is a match for an incoming packet. The process of deciding the right scope starts with all Scopes at the root level. If a match occure, all child Scopes are tested. If a child as match, its children are tested and so on. 

DaAPI is looking for the best Scope match by counting the tree depth. The higher the number (the more nested the scope is) the more likely to be choosen. 

> Even if it is possible to have two different scopes with the same depth, this is considered as design error. However, DaAPi will choose the scope first added into the tree, to process the packet. 


To explore this meachnismus in more detailed, we assume we have three different incoming packets. We lookng at the characteriticas: relay agent address and DUID.


| Packet   | Relay Agent  | DUID  |
| ------------- | -------------:| -------------:|
| A  | 3000:1180:0000:00**2**::1  | UUID: 7c10c5bf-41f7-4105-b406-586627527f66
| B  | 3000:1180:0000:0**30**::1 | L2: 80-59-7A-D2-97-EA
| C  | 3000:1180:0000:0**30**::1 | L2: 4A-F3-C8-A5-E9-4A

The scope tree with resolvers is displayed in the next picture.

![the scenario: scopes with resolvers](images/scope-hierarchy-resolver-tree.png)

> The [pseudo resolver](implemented-resolvers.md#pseudo) is always a match but unlike others, it doens't increase the depth counter. The pseudo resolver can be used to create this type of hierarchy.

This configuration has only one Scope at the root level, named "main". Main uses the pseudo resolver. Hence, it is always a match for each incoming packets, but the depth counter is still zero.

But, the root scope main is match, so the next level will be tested. At the second level, we find the scopes "core facility 1", "core facility 2" and "core facility 3". But again, because the pseudo resolver is used, all of them will be match.

"core facility 1" has no child scopes. The depth counter is still 0. "core facility 2" is tested. It is a match, but the depth counter is still zero. But this Scope has children, that are now evaluated.  

### Packet A
Packet A, because of its relay agent address is a match for the Scope "VLAN 2 devices". The depth counter is now 1.  This scope has no children, so nothing more to explore in the depth of the tree. The other scopes on the same level or no match either, so the depth counter stays at 1. "VLAN 30 devices" has children, but the Scope itselfs is not a match.

"core facility 3" is a match, but the depth counter is not increased. Nor are children registered.

So, the processs choose "VLAN 2 devices" with a depth counter of 1, as the matching scope.

![finding the most specific scope for packet A](images/scope-hierarchy-resolver-tree-packet-a-matches.png)

### Packet B
Packet B,because of its relay agent address won't be a match for the Scope "VLAN 2 devices","VLAN 3 devices"and "VLAN 20 devices" but for "VLAN 30 devices". The depth counter is now 1. This scope has children. However, both child scope demands a different DUID as specified in the packet. So no match occured, the counter is still 1.


"core facility 3" is a match, but the depth counter is not increased. Nor are children registered.

So, the processs choose "VLAN 30 devices" with a depth counter of 1, as the matching scope.

![finding the most specific scope for packet B](images/scope-hierarchy-resolver-tree-packet-b-matches.png)

### Packet C
Packet C,because of its relay agent address won't be a match for the Scope "VLAN 2 devices","VLAN 3 devices"and "VLAN 20 devices" but for "VLAN 30 devices". The depth counter is now 1. This scope has children. The first child, name "VLAN 30 special customer 1" is a match. The counter is increased by one and has the value of 2 now. The second child, is not a match. So, the counter is still 2.

"core facility 3" is a match, but the depth counter is not increased. Nor are children registered.

So, the processs choose "VLAN 30 special customer 1" with a depth counter of 2, as the matching scope.

![finding the most specific scope for packet C](images/scope-hierarchy-resolver-tree-packet-c-matches.png)
