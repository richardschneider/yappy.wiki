0. Secure audit logging (sally)
1. Standard express request/response middlware (compression, bodyParser, ...)
2. Multi-tenancy - determines the tenant based on the URL
3. Resource/document munging
   * Redact - removing sensitive data
   * Metadata - adding `_metadata` and preventing access to other tenant's data
   * Upgrade - gradual upgrade of a resource
4. Mini applications (plug-ins)
   * `/api/media`
   * `/api/:type`
   * `/forex`
   * `/api-test`

When a lower ring needs access to a equal or higher ring it must call the server via `myself` - [dog food #70](https://github.com/richardschneider/ecom/issues/70) 