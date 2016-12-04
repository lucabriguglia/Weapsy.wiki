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

![weapsywriting 1](https://cloud.githubusercontent.com/assets/8679253/20868301/4724a222-ba50-11e6-9a5f-61e3122f6141.png)