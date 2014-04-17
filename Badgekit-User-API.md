Adding users to Badgekit via the User API:

Users may be added and removed (or have their permissions modified) via API calls.  Note that these calls are not to Badgekit API, but to Badgekit itself.

The endpoints are:

* **POST** /api/user
* **DELETE** /api/user

### Expected request

Requests should be sent as `application/json`.

```
HTTP/1.1

Content-Type: application/json

{
  "auth": (encoded JWT, see below),
  "email": "edogg@example.org",
  "context": {**"system"**: "SystemSlug", "issuer": "IssuerSlug", "program": "ProgramSlug"},
  "permissions": {"canDraft": true, "canPublish": true, "canReview": true}
}
```

Note that "issuer" and "program" within "context" are optional.  If a permission type is omitted, it defaults to false.

### Authentication

The auth parameter of the request should be encoded as a JWT token using the Badgekit User API's secret (note that this is NOT the same as Badgekit API's secrets).  The decoded JWT should look like:
