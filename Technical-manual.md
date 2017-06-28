This technical manual describes how to install, administer and develop the DINA-Web system. Note that parts of the manual are on the [Redmine wiki](https://support.dina-web.net/projects/dina-web-collection-management-system/wiki/Wiki) and not public.

See also (Guidelines)[https://github.com/DINA-Web/guidelines].

## Technology stack

- Front-end using Ember.js
- Back-end using different tools to create JSON-API -compatible RESTful API's. See [JSON-API guidelines](https://github.com/DINA-Web/guidelines) for how to apply the JSON-API-standard.
- User management based on Keycloak.
- Modularization using Docker. See Docker practices. [LINK]
- Collection database using a open-source relational database (starting with MySQL) and [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model).
- Taxonomy backend to be decided later, based on evaluations of different tools.

## Technical details

- Start with mostly free-text data fields, move into more normalized structure later if needed. See [DINA collections data model](https://github.com/DINA-Web/dina-collections-data-model) for details.
   - Core collection units normalized (collected/catalogued/identified etc. units)
   - Localities normalized, but free-text allowed also
   - Taxonomy normalized later
- Recording revision history TBD @todo
- Module failure policy TBD @todo

## User flow 

### 1. User account management

Example of a chart made with draw.io:

![](https://github.com/DINA-Web/documentation/blob/master/charts/user-management-flow.png)


## Technical documentation maintained elsewhere

- Data model
   - [DINA collections data model -respository](https://github.com/DINA-Web/dina-collections-data-model)
   - [DINA collections entities and attributes -wiki](https://www.dina-project.net/wiki/DINA_collections_entities_and_attributes)
- [DINA Guidelines -repository](https://github.com/DINA-Web/guidelines)
- [Technical news -blog](http://blog.dina-web.net/) (partly outdated)
- [Currently available services](https://dina-web.net/)
