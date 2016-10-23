Each folder in the domain project is an aggregate.

The aggregate is self-contained, it has its own entities, commands, handlers and events.

The following is the structure of a typical aggregate folder:

* Site _(Aggregate Root)_
* SiteLocalisation _(Value Object)_
* ISiteRepository
* Commands
 * CreateSite
* Handlers
 * CreateSiteHandler
* Validators
 * CreateSiteValidator
* Rules
 * SiteRules

