---
name: bruno-api-docs
description: Maintain Bruno OpenCollection YAML requests when backend routes or request schemas change.
---

# bruno-api-docs

1. Trace each changed route through its router prefix, authentication middleware and schema. Compare that contract to the corresponding collection request.
2. Follow a neighboring request for the installed Bruno format. Use environment variables for hosts and credentials and synthetic example bodies.
3. Validate changed YAML and compare method, path, parameters and body fields against the route. Report untested requests.
