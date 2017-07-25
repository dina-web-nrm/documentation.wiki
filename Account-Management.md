Account management system can be used to manage
- Users
- Organizations including projects
- Collections?
- Roles

## User types/roles

**Superuser** (= Sysadmin) 
Keycloak user that has full access to all features on Keycloak. Not a DINA UI user (at least not yet).

**Administrator**
Can approve new users to use DINA UI.

**Collection/Organization administrator**
WILL NOT BE IMPLEMENTED YET. Can approve new users to use a single collection/organization on the DINA UI.

**Basic user**
Approved by admin. Can login to DINA UI, to add and edit specimens.
Since there are not yet multiple collections, there's no need of managing rights per collection.

**Unapproved user**
User that has not been approved by admin. Cannot login to DINA.

## User flow 

### 1. User account management

Example of a diagram made with draw.io. Numbers referring to issues on Redmine.

![](https://github.com/DINA-Web/documentation/blob/master/charts/user-management-flow.png)

