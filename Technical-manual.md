This technical manual describes the technical side of DINA-Web and its modules.

* [All repositories on Github](https://github.com/DINA-Web) - many of these contain detailed installation instructions
* See home page for [links to module user interfaces](https://github.com/DINA-Web/documentation/wiki).

## Documentation and guidelines

**Note that part of the documentation is on the [Redmine wiki](https://support.dina-web.net/projects/dina-web-collection-management-system/wiki/Wiki) and not public.**

* [Documentation](https://github.com/DINA-Web/documentation/wiki) - this wiki
* [DINA Schema](https://github.com/DINA-Web/dina-schema) - API documentation service
* [[Development manual]] - practical guidelines in this wiki

Guidelines provide recommendations and best practices on how to build the DINA system in a consistent manner. **Note that the guidelines are currently (12/2017) behind many latest developments.**

* [Guidelines](https://github.com/DINA-Web/guidelines)
   * [Guidelines repository](https://github.com/DINA-Web/guidelines)** - UPDATED CONTINUOUSLY, PARTLY OUTDATED
   * [Licensing guidelines](https://dina-web.net/licensing.html) - DRAFT
   * [Batch import guidelines](https://github.com/DINA-Web/batch-import) - OLD

## Collections management

Collections management module is a tool for managing specimen data.

* Collections management module
   * [Frontend UI for collections](https://github.com/DINA-Web/dina-collections-ui)
   * [Backend API for collections](https://github.com/DINA-Web/collections)
   * [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model)
   * [DINA collections data model use cases](https://github.com/DINA-Web/dina-collections-data-model-use-cases)
   * [DINA Semantic UI](https://github.com/DINA-Web/dina-semantic-ui)

## Accounts management (user management)

Accounts management is used for managing user accounts, authentication and permissions.

Currently (12/2017) user management is handled using plain dockerized Keycloak with UI design customized for DINA. The Accounts management module is not currently developed further, but its status will be reviewed later.

* [Keycloak-docker](https://github.com/DINA-Web/keycloak-docker) Keycloak with UI design customized for DINA
* [Accounts management module](https://github.com/DINA-Web/accounts-docker) - STOPPED AT LEAST TEMPORARILY

## Taxonomy management

Taxonomy management module will be used to manage taxon names and classifications. Currently (12/2017) a mockup API is used for support the collections management module development. Development of a taxonomy module will be reviewed later.

* [Slim-taxonomy](https://github.com/DINA-Web/slim-taxonomy) - Mockup API

## Media Server
 * [mediaserver-module](https://github.com/DINA-Web/mediaserver-module)

## Other

* [seqdb Docker](https://github.com/DINA-Web/seqdb-docker)
* [Proxy Docker](https://github.com/DINA-Web/proxy-docker) - Common reverse proxy for dockerized services

## Old repositories

Old beta collection management module consists of these repositories:

* [Classifications API](https://github.com/DINA-Web/classifications-api) - REST API for ALA name matching tool
* [Collections UI](https://github.com/DINA-Web/collections-ui)
* [Collections API](https://github.com/DINA-Web/collections-api)
* [Bootstrap](https://github.com/DINA-Web/bootstrap) - Collection management dockerized