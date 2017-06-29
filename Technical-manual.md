This technical manual describes the technical side of DINA-Web and its modules, as well as decisions, plans and operating instructions. Many of the [repositories](https://github.com/DINA-Web) also contain technical details. 

## Guidelines

Guidelines document both binding and recommended practices

* [JSON-API (Web-API  guidelines)](https://github.com/DINA-Web/guidelines/blob/master/DINA-Web-API-Guidelines.md) - WORK-IN-PROGRESS
* [Style guidelines](https://dina-web.net/style.html) - DRAFT
* [Licensing guidelines](https://dina-web.net/licensing.html) - DRAFT?
* [Release guidelines](https://github.com/DINA-Web/guidelines/blob/master/DINA-Web-Release-Guidelines.md) - DRAFT
* [Quality Assurance guidelines](https://github.com/DINA-Web/guidelines/blob/master/DINA-Web-QA-Guidelines.md) - DRAFT
* [Security guidelines](https://github.com/DINA-Web/guidelines/blob/master/DINA-Cybersecurity-Guidelines.md) - DRAFT
* [Batch import guidelines](https://github.com/DINA-Web/batch-import) - OLD?

## Technical overview

- Front-end using Ember.js
- Back-end using different tools to create JSON-API -compatible RESTful API's. See [JSON-API guidelines](https://github.com/DINA-Web/guidelines) for how to apply the JSON-API-standard.
- User management based on Keycloak, UI built with Ember.js.
- Modularization using Docker. See [[Docker practices]].
- Collection database using a open-source relational database (starting with MySQL) and the core of [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model).
- Taxonomy backend to be decided later, based on evaluations of different tools, mainly GBIF checklistbank and ALA name matching tool.

## Technical details

- Start with mostly free-text data fields, move into more normalized structure later if needed. See [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model) for details.
   - Core collection units normalized (collected/catalogued/identified etc. units)
   - Localities normalized, but free-text allowed also
   - Taxonomy normalized later
- Recording revision history TBD @todo
- Module failure policy TBD @todo
- Deployment practices, to both testing and production environment @todo
- Backups @todo
- Guidelines to follow TBD @todo

## Technical documentation maintained elsewhere

Note that part of the documentation is on the [Redmine wiki](https://support.dina-web.net/projects/dina-web-collection-management-system/wiki/Wiki) and not public.

- Data model
   - [DINA collections data model -respository](https://github.com/DINA-Web/dina-collections-data-model)
   - [DINA collections entities and attributes -wiki](https://www.dina-project.net/wiki/DINA_collections_entities_and_attributes)
- [Technical news -blog](http://blog.dina-web.net/) (partly outdated)
- [Currently available services](https://dina-web.net/)
