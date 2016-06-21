Weapsy is an ASP.NET Core CMS based on DDD and CQRS.

Each write operation is represented by a command and after the operation is completed successfully one or more events are published by an internal dispatcher.
It's extremely easy to subscribe to any domain events. 

UI => Command => CommandHandler => Events => EventHandlers

Weapsy can be extended with custom apps.
An app can display content through modules or pages.
The first app included is the Text app used to create html modules.
The second one is going to be the Blog app.

