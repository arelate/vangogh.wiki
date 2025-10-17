`vangogh` uses a authentication and authorization model based on permissions. Each user has a specific role, each role has a set of permissions and upon successful authentication - a session is created and is granted permissions available to that user's role.

All `vangogh` content pages require authentication and some require authorization (user role must allow visiting that page). That means that at least one user needs to be present in order to access `vangogh`.

# vangogh roles

`vangogh` has the following permission groups:

- `Browse`: grants access to Updates, Search pages and product details (excluding downloads)
- `Downloads`: grants ability to see and download owned products
- `API`: grants API access and ability to use clients, e.g. `theo`
- `GOG`: grants read and write access to GOG.com account data, e.g. wishlist and account tags
- `Debug`: grants access to debug data, e.g. logs and product debug data

`vangogh` has the following roles that grant persmissions:

|Role|Browse|Downloads|API|GOG|Debug|
|-|-|-|-|-|-|
|`admin`|✅|✅|✅|✅|✅|
|`user`|✅|✅|✅|❌|❌|
|`demo`|✅|❌|❌|❌|❌|

The source of truth for roles and permissions is [located here](https://github.com/arelate/vangogh/blob/main/perm/permissions.go).

# vangogh authorization and GOG.com games sharing guidelines

`vangogh` assumes you follow GOG.com [games sharing guidelines](https://support.gog.com/hc/en-us/articles/212184489-Can-I-share-games-with-others-?product=gog). Just like GOG.com, we trust you that this will not be abused. This means that user management is implemented as a set of CLI commands and has a bit of friction by design. There are no plans to build GUI or streamline user management at the moment. `vangogh` administrators would need to setup this once and this authorization model is expected to work without maintenance.

# User management with CLI

User management is implemented as CLI commands. All command examples below that say `vangogh users ...` mean `vangogh` binary. For example for `docker compose` installation you would execute this as `docker compose exec vangogh vangogh users ...`. 

## Creating vangogh users

To create users run `vangogh users -action create -username {username} -password {password} -role {role}`. All three parameters are required. `{username}` is a desired username, e.g. `john_smith`, `{password}` is a desired password, e.g. `my9-secure-password#` and `{role}` is `admin`, `user` or `demo`. 

`vangogh` doesn't enforce password requirements (other than requiring it). If in doubt, use [best practices](https://www.cisa.gov/secure-our-world/use-strong-passwords).

`vangogh` doesn't store passwords, and there is no way to display or recover original password. Make sure to safe password in a safe place as it will be required for all other operations.

## Changing user password

To change password run `vangogh users -action change-password -username {username} -password {password} -new-password {new-password}`. All three parameters are required.

## Deleting a user

To delete a user run `vangogh users -action delete -username {username} -password {password}`. Both parameters are required.

When deleting a user all this user sessions will be cleared and this user will be logged out in all browsers and client.

## Changing user role

There is no command to change user role. In order to change user role you'll need to delete that user and create with a desired role.

## Listing all users and their roles

To list all users and their roles, run `vangogh users -action list`.

# Additional information

## All content pages require authentication

Previously, `vangogh` didn't have any authentication requirements and most pages were accessible without any credentials. This is no longer true and all content pages require authentication, and some require proper authorization, e.g. downloads or debug data.

## User sessions - duration, sharing, logging out

User sessions are created for 90 days and expire after that. Every successful authentication would return session key that would be the same for the same user on different devices. What that means is that logging out on one device would also log that user out on all other devices. This behaviour might change in the future. 

## Connecting theo to vangogh

`theo` v0.3.17 and older have implemented support for vangogh authentication (for users with `API` and `Downloads` access permissions). Check out the [instructions to connect theo to vangogh](https://github.com/arelate/theo?tab=readme-ov-file#configure-theo-to-connect-to-vangogh).
