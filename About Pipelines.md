# About pipelines

DaAPI is shiped with a built in notification pipeline. The intention of this component is to interact with other systems easily. 

A pipeline consists of three different elements: Trigger, Condition and Actor.

> In the current version, this system is build to serve a very, very specific use case. In the [upcoming releases](roadmap), we will include a lot more Triggers, Conditions and Actors to make this feature more useful for a lot of different use cases.

## Trigger
A trigger can be understand as the source of event, the reason. It can be an update of lease, the filtering of packet, or that an scope has no free addresses anymore. The occurance of a trigger, is the start of each pipeline.

Each Trigger, can carry details about the event. Details about the lease, the scope etc. This information is available in Conditions and Actors.

## Condition
A Condition is the second stage of a pipeline. The purpose of a condition is to make a decission if the trigger with its specific information is eligble to fire an Actor.

Maybe, not each scope should sent an alert, if a scope address space is exhausted. Or not every change of a binding should trigger a static route creation.

## Actor

Actor are the last part in a pipeline and responsible for executing an action. The type of action is determinate by the type of Actor, but the specific paramter are based on information from the trigger.

An actor can execute a script, create a route or sending a message.
