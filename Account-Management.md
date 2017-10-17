Users of the DINA system are managed with Keycloak. Account management module is built on Kaycloak, with the goal of providing simple UI for collection managers to manage user accounts within their collection.

Currently (10/2017) the Account management module can handle
- Self-registration with email verification
- Enabling & disabling users by administrator
- Registration done by administrator
- User login, logout & password recovery

Other modules in development should do login/logout through the Keycloak Alpha instance at https://alpha-sso.dina-project.net The user accounts on this instance can be wiped nightly, so if stable accounts are needed, they have to be added to the deployment script (or other solutions discussed).

## User types/roles

**Keycloak master user**
Highest user level in Keycloak, can create and edit the DINA realm.

**Superuser** (= Sysadmin) 
Keycloak user that has full access to all features on the DINA realm on Keycloak. Not a DINA UI user (at least not yet).

**Administrator**
Can approve new basic users.

**Basic user**
Approved by admin. Can login to DINA collections module to add and edit specimens.
Since there are not yet multiple collections, there's no need of managing rights per collection.

**Unapproved user**
User that has not been approved by admin. Cannot login to DINA.

**Collection/Organization administrator** (TO BE DONE LATER)
Can approve new users to use a single collection/organization on the DINA collections module.



## User flow 

### 1. User account management

Example of a diagram made with draw.io. Numbers referring to issues on Redmine.

![](https://github.com/DINA-Web/documentation/blob/master/charts/user-management-flow.png)

## Password policy

- 8-n characters
- 1-n special character(s)
- Can be same as previous password 

