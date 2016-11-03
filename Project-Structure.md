_(I'm currently working on this topic)_

**Weapsy**

ASP.NET Core Web Application (it will be renamed to Weapsy.Web)

***

**Weapsy.DependencyConfigurator**

Contains an Autofac module used to register the services.

***

**Weapsy.Infrastructure**

This library contains all the basic interfaces and shared classes.

***

**Weapsy.Domain**

The Domain project contains all the business logic.

[https://github.com/weapsy/Weapsy/wiki/Domain-Project](https://github.com/weapsy/Weapsy/wiki/Domain-Project)

***

**Weapsy.Domain.Data.SqlServer**

First data provider created, contains the implementations of domain repositories for SqlServer.

***

**Weapsy.Domain.EventStore.SqlServer**

Same as above but used to store the domain events.

***

**Weapsy.Mvc**

This library contains all the basic classes used to implement functionalities for Mvc. 

***

**Weapsy.Reporting**

The Reporting project has the view models and the facades used to display content in the UI.
That means that we are not using any domain model to display the data.

***

**Weapsy.Reporting.Data.Default**

This contains the default implementations of the reporting interfaces.

"Default" means that we read data from domain repositories and transform it in view models for the UI based on the current domain data implementation (default one is SqlServer). So even if the domain data provider is, let's say, MySql we don't have to change anything for our view models.

In this way write and read operations are completely decoupled. This give us the opportunity to create the read model we prefer without worrying about our domain.

The second implementation I would like to include in to the project is read model with denormalised data. It can be created easily thanks to domain events. We can subscribe to any of those events and save our new data as required.    

***

**Weapsy.Services**

Infrastructure services like Mail, SMS etc.