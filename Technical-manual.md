This technical manual describes the technical side of DINA-Web and its modules, as well as decisions, plans and operating instructions. Many of the [repositories](https://github.com/DINA-Web) also contain technical details. 

## Repositories

All repositories are on [Github](https://github.com/DINA-Web). Not all of them are in active use.

The most important repositories are:

* [Documentation](https://github.com/DINA-Web/documentation)
* [Guidelines](https://github.com/DINA-Web/guidelines)
* Collections management module
   * Repository to be added
   * [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model)
   * [DINA collections data model use cases](https://github.com/DINA-Web/dina-collections-data-model-use-cases)
* Acccounts management module (aka User management module)
   * [Accounts Docker](https://github.com/DINA-Web/accounts-docker) - development branch
* Taxonomy module
   * [Classifications API](https://github.com/DINA-Web/classifications-api)
* [seqdb Docker](https://github.com/DINA-Web/seqdb-docker)
* [Proxy Docker](https://github.com/DINA-Web/proxy-docker)

Old beta collection management module consists of these repositories:

* [Collections UI](https://github.com/DINA-Web/collections-ui)
* [Collections API](https://github.com/DINA-Web/collections-api)
* [Bootstrap](https://github.com/DINA-Web/bootstrap) - Collection management dockerized

## Guidelines and documentation

Note that part of the documentation is on the [Redmine wiki](https://support.dina-web.net/projects/dina-web-collection-management-system/wiki/Wiki) and not public.

### Guidelines

Guidelines provide recommendations and best practices on how to build the DINA system in a consistent manner.

* **[Guidelines repository](https://github.com/DINA-Web/guidelines)** - UPDATED CONTINUOUSLY
* [Licensing guidelines](https://dina-web.net/licensing.html) - DRAFT
* [Batch import guidelines](https://github.com/DINA-Web/batch-import) - OLD

### Technical documentation elsewhere

- [Technical news -blog](http://blog.dina-web.net/) (OUTDATED)
- [Currently available services](https://dina-web.net/) (OUTDATED)

## Technical overview

### Backend

Docker
- Virtualization of some services
- Use mostly docker-compose to manage containers

MySQL
- Accounts module Keycloak database
- Collections module database

Keycloak
- Account & user management

Java
- Most backend developmemt

Wildfly
- Most backend development

JUnit?
- Testing

Nginx
- Web servers
- Proxy servers

JSON-API
- Standard for basic features for web services (e.g. using verbs, basic response structure, pagination, sorting).
- May be deviated from if third-party tool has other kind of stable and restful API (= no need to wrap everything)

Blueprint API and JSON Schema
- Documenting and validating API's

### Frontend

JavaScript
- Including Node.js & NPM

Ember.js
- Accounts module UI

React + Redux
- Collections module
- Includes tools for managing development & builds, e.g. Webpack, Grunt?

### Supporting tools

Git & Github

Travis CI
- Continuous integration and testing

### Possible tools **TBD**

Taxonomy tools
- GBIF Checklistbank
- ALA name matching tool
- Taxonworks
