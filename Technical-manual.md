This technical manual describes the technical side of DINA-Web and its modules, as well as decisions, plans and operating instructions. Many of the [repositories](https://github.com/DINA-Web) also contain technical details. 




## Repositories

All repositories are on [Github](https://github.com/DINA-Web). Not all of them are in active use.

The most important repositories are:

* [Documentation](https://github.com/DINA-Web/documentation)
* [Guidelines](https://github.com/DINA-Web/guidelines)
* Collections management module
   * [Collections UI](https://github.com/DINA-Web/collections-ui)
   * [Collections API](https://github.com/DINA-Web/collections-api)
   * [Bootstrap](https://github.com/DINA-Web/bootstrap) - Collection management dockerized
* Data model
   * [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model)
   * [DINA collections data model use cases](https://github.com/DINA-Web/dina-collections-data-model-use-cases)
* User management module (aka Accounts management module)
   * [User management Keycloak](https://github.com/idali0226/user-management-keycloak) - under idali0226
   * [Accounts Docker](https://github.com/DINA-Web/accounts-docker)
* Taxonomy management module
   * [Classifications API](https://github.com/DINA-Web/classifications-api)
* [seqdb Docker](https://github.com/DINA-Web/seqdb-docker)
* [Proxy Docker](https://github.com/DINA-Web/proxy-docker)




## Guidelines and documentation

Note that part of the documentation is on the [Redmine wiki](https://support.dina-web.net/projects/dina-web-collection-management-system/wiki/Wiki) and not public.

### Guidelines

Guidelines provide recommendations and best practices on how to build the DINA system in a consistent manner.

* **[Guidelines repository, issue-31 branch](https://github.com/DINA-Web/guidelines/tree/issue-31)** - UPDATED CONTINUOUSLY
* [Licensing guidelines](https://dina-web.net/licensing.html) - DRAFT?
* [Batch import guidelines](https://github.com/DINA-Web/batch-import) - OLD?

- Recording revision history TBD @todo
- Module failure policy TBD @todo
- Deployment practices, to both testing and production environment @todo
- Backups @todo

### Technical documentation elsewhere

- [Technical news -blog](http://blog.dina-web.net/) (PARTLY OUTDATED)
- [Currently available services](https://dina-web.net/) (PARTLY OUTDATED)




## Technical overview

- Front-end using Ember.js
- Back-end using different tools to create JSON-API -compatible RESTful API's. See [JSON-API guidelines](https://github.com/DINA-Web/guidelines) for how to apply the JSON-API-standard.
- User management based on Keycloak, UI built with Ember.js.
- Modularization using Docker. See [[Docker practices]].
- Collection database using a open-source relational database (starting with MySQL) and the core of [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model).
- Taxonomy backend to be decided later, based on evaluations of different tools, mainly GBIF checklistbank and ALA name matching tool.
- Start with mostly free-text data fields, move into more normalized structure later if needed. See [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model) for details.
   - Core collection units normalized (collected/catalogued/identified etc. units)
