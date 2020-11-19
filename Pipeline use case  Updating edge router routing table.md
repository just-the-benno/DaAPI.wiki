# Use case: Updating of edge router's static route table

> Currently, this is the only supported use case of the pipeline system. But, more is on its way. Check out the [roadmap](roadmap) to see upcoming features.

## Motitvation

In this scenario, a Cisco device running NX-OS - seems like no version and device has the included the feature - is used as a layer 3 DHCPv6 relay agent. It encapsulated traffic received on its VLAN interfaces and sent it via unicast to a server running DaAPI. 

![relay agent receives multicast and sent it has unicast to DaAPI](images/pipeline-usecase-updating-nxos-routing-table-relay-forward.png)

If a response is received, the inner packet is decapsulated and sent to the link-local address. 

![relay agent receives a unicast packet from the response and relays it to the client via unicast](images/pipeline-usecase-updating-nxos-routing-table-relay-reply.png)

 A device "behind" the DHCPv6 client can send a packet into the network, but the response will be thrown away, because there is no route to the network. Unlike DHCPv6 relay agent, running IOS or IOS-XE, which create routes based on "sniffed" prefixes, NX-OS device doesn't create static routes due to a received reply.

![a request can be sent, but responses are dropped by NX-OS device](images/pipeline-usecase-updating-nxos-routing-table-response-from-the-internet.png)

The built-in pipeline system can help with this issue by offering an actor that can create a static route for NX-OS devices.

> There seems to be another bug with the DHCPv6 relay agent features. A response sent to the client uses the server address as the source address instead of its link-local address. Some LDRA filter these packets.

## Configure the NX-OS device

The [NxOsStaticRouteUpdaterNotificationActor](https://github.com/just-the-benno/DaAPI/blob/master/src/DaAPI.Core/Notifications/Actors/NxOsStaticRouteUpdaterNotificationActor.cs) uses the NX-OS API to sent the CLI command to add or remove a static route. Besides, it is recommended to create a single user for this purpose with the only rights to execute the »ipv6 route« and »no ipv6 route« command.

The [NX-OS API](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/6-x/programmability/guide/b_Cisco_Nexus_9000_Series_NX-OS_Programmability_Guide/b_Cisco_Nexus_9000_Series_NX-OS_Programmability_Guide_chapter_011.html) is per default not activated on most devices.  

```
!enabling the feature
feature nxapi

! set the vrf. If the API should be available for any vrf (not recommended), the next command can be skipped
nxapi use-vrf <MANAGEMENT-VRF-NAME>

! define the user role, that only can add and remove ipv6 static routes, and save the configuration
role name DaAPI-DHCPv6
  rule 5 permit command copy run sta
  rule 4 permit command config t ; no ipv6 route *
  rule 3 permit command config t ; ipv6 route *
  rule 2 permit command show ipv6 route
  rule 1 deny command show *

username <username> password <Password> role  DaAPI-DHCPv6

```

## Creating the Pipeline

The next step is to create the Pipeline in DaAPI. In the menu, choose Pipeline and then hit the »New« button.

![To create a pipeline, select »Pipelines« in the menu and choose »New«](images/pipeline-usecase-updating-nxos-routing-table-create-pipeline.png)


You can choose any name. The name will be displayed in the overview and logs.


### The Trigger

Choose »Edge router binding updated« as the trigger because a route update (add or remove) is the consequence of an updated lease. Four possible reasons for this trigger exists.

1. A new lease with a prefix binding is created (create)
2. A prefix was added to an existing lease (create)
3. A prefix was removed from an existing lease (remove)
4. The lease has been canceled or is expired etc. (remove)


![Select the trigger »Edge router binding updated«](images/pipeline-usecase-updating-nxos-routing-table-select-trigger.png)

### The Condition

Depending on your network and needs, you need to decide which Scopes should result in what NX-OS device in need of a route update. If you have only one NX-OS device for all your Scope, a wise choice would be to selected your main Scope and include its children as well. If you have multiple sites, maybe creating a pipeline for each site (always with a different condition) is the right choice.

So, choosing the condition »DHCPv6 Scopes« is overall the right decision.

> The option »Include Childscopes?« means that the condition is also satisfied if the lease doesn't belong to the select Scope, but it belongs to a child, grandchild, or any other ancestor.  

![Choose as the condition »DHCPv6 Scopes« and carefully select the required Scopes](images/pipeline-usecase-updating-nxos-routing-table-choose-condition.png)

### The Actor

You should select »HTTPS based NX-OS static router updater« as an actor. To work correctly, this actor needs to know three properties.
+ The URL of the NX-OS device. It has to start with https:// and can include an IP address or DNS name. Noteworthy is that the machine running DAPI can resolve the name and reach the IP address.
+ The username the actor should use to connect to the NX-OS device. It should be the username created in the steps before.
+ The password for the username the actor should use to connect to the NX-OS device. It should be the same password that was used in the steps before. It needs to be a plain text password. 

The last step is to hit the »Create« to create the Pipeline.

![HTTPS based NX-OS static router updater has three properties: URL, username, and password](images/pipeline-usecase-updating-nxos-routing-table-actor-configuration.png)