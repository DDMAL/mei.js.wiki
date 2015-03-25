# Roadmap

Two components:

 1. MEI Events: A generic event system
 2. MEI Storage: A storage manager for maintaining the current data model, which is the MEI file(s) that are loaded in the editorial application

## Events System

The Events System manages communication between different components. It uses the publish method for components wishing to make changes available to other components, and subscribe for components wishing to be notified of certain events that have happened somewhere else in the application.

The events system can manage "specific" or "generic" notifications as fallbacks. So a component can register itself for a specific notification, but if that notification is not available, it will also accept a generic notification as well. For example:

    mei.Events.subscribe('myComponent', ['SpecificEventMessage', 'GenericEventMessage'], myCallbackFunction, [args])

In this instance, `myCallbackFunction` is subscribed to both `SpecificEventMessage` and `GenericEventMessage`, but if it receives `SpecificEventMessage` then it will not be triggered again for `GenericEventMessage`.

Each component should register itself with a channel ID. Care should be exercised to ensure that your module uses a globally unique namespace, so it is recommended that you use reverse domain name notation for your module ID. **The reverse domain `org.music-encoding.` is reserved for components published by the MEI Technical Team.**

### Grouping Events: A proposal

In some cases it may be useful to group events according to their function. For example:

 - `render:PageShouldRender`
 - `render:DocumentShouldRender`
 - `validate:DocumentShouldValidate`
 - `validate:DocumentDidValidate`
 - `document:DocumentWillLoad`
 - `document:DocumentDidLoad`

This is simply a string convention for the event messages.

# Storage Manager

It is recognized that many different components will need access to a representation of the MEI file that has been loaded in the browser. This proposal is to create a MEI Storage Manager component that will serve as a 'gatekeeper' to accessing, transforming, and validating changes to a canonical representation of the MEI file. 

There are three types of access to the canonical data that we can envison:
 - Some components will just need 'read-only' access to the canonical representation.
 - Some components will need read/write access to the canonical representation.
 - Some components will need to validate changes to the canonical representation to verify that it is in a consistent state.

The most complex access is the read/write component. To prevent multiple components from making conflicting changes to the canonical representation, the read write component should first request a lock from the storage manager. If the representation is already locked (due to another update taking place), the storage manager will not grant the lock, and the component should wait. **[NB: Should we have a 'waiting for lock' queue?]**

If the storage manager grants the lock it will return a unique key. The component must then provide the key to its request to change the canonical representation. When the change has finished, the storage manager will invalidate the key and release the lock automatically.

