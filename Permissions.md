Permission are used to determine if an user/account is allowed to perform an activity. The [Apache Shiro](http://shiro.apache.org/permissions.html) scheme is used.  Permissions are grouped in a `Role` and a user/account can be member of many roles.

## Resource

Access to a resource (product, customer, etc.) is controlled by the resource permissions; which contain the resource type, an activity name and the resource id.  For example, `api:product:change` allows changing of all products; where as `api:customer:view:123` allows viewing of the specific customer.

The supported activities are `create`, `view`, `change`, `delete` and `find`.

## Classified information

Classified information is data that is claimed to be sensitive information that requires protection of confidentiality or integrity.  This information is assigned one the following security levels

By default the server never releases classified information in the plain.  The information is always redacted as `███████`.  A special call to the service is made to get the plain text version and of course a permission is required, which contains the security level, resource type, the activity name, resource id and classified information field name, such as `restricted:customer:view:123:dob`.

The supported activities are `view` get the plain text version and `change` create and/or update classified information.
## Service permission
 