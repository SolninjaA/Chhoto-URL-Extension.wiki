A correct reverse proxy configuration is recommended to use this extension.

## Traefik


### Labels
This configuration has been tested, and **works**.
```yaml
labels:
  # ...Your preexisting configuration
  - traefik.http.middlewares.cors.headers.accesscontrolallowmethods=GET,POST,DELETE
  - traefik.http.middlewares.cors.headers.accesscontrolallowheaders=origin, X-API-Key, content-type, x-requested-with, accept
  - traefik.http.middlewares.cors.headers.accesscontrolalloworiginlist=*
  - traefik.http.middlewares.cors.headers.addvaryheader=true
  - traefik.http.middlewares.cors.headers.accesscontrolmaxage=100
  - traefik.http.routers.chhoto-url-https.middlewares=cors
```

### YAML
Note: this configuration has not been tested. This is a translation from the labels configuration above.
```yaml
http:
  middlewares:
    cors:
      headers:
        accessControlAllowMethods:
          - GET
          - POST
          - DELETE
        accessControlAllowHeaders: "origin, X-API-Key, content-type, x-requested-with, accept"
        accessControlAllowOriginList: "*"
        accessControlMaxAge: 100
        addVaryHeader: true
```

### Others
Please see [here](https://doc.traefik.io/traefik/middlewares/http/headers/#cors-headers), select your desired configuration time, and copy the values in the above sections.