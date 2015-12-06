Permission are used to determine if an user/account is allowed to perform an activity. The [Apache Shiro](http://shiro.apache.org/permissions.html) scheme is used.  Permissions are grouped in a `Role` and a user/account can be member of many roles.

## Resource permissions

Access to a resource (product, customer, etc.) is controlled by the resource permissions; which contain the resource type, an activity name and the resource id.  For example, `api:product:change` allows changing of all products; where as `api:customer:view:123` allows viewing of the specific customer.

The supported activities are `create`, `view`, `change`, `delete` and `find`.

## Classified information permissions

## Service permission
 