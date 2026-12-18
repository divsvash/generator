---
'@asyncapi/keeper': patch
---

Register `ajv-formats` on the shared AJV instance so JSON Schema `format` keywords such as `date-time`, `email` and `uuid` are validated instead of silently ignored.
