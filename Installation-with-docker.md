The recommended way to install `vangogh` is with [docker compose](https://docs.docker.com/compose/):

- create a `compose.yml` file (this minimal example omits common settings like network, restart, etc):

```yaml
version: '3'
services:
  vangogh:
    container_name: vangogh
    image: ghcr.io/arelate/vangogh:latest
    environment:
    # Set operating systems, languages, etc - customize to your needs
      - VANGOGH_OS=Windows # possible values: Windows, macOS, Linux
      - VANGOGH_LANG-CODE=en # see all possible values in https://github.com/arelate/southern_light/blob/main/gog_integration/languages.go  
      - VANGOGH_NO-PATCHES=true # this disables individual patches downloads
    # Uncomment (remove leading # in the line below) to disable DLCs downloads
    # - VANGOGH_NO-DLCS=true 
    # Uncomment (remove leading # in the line below) to disable extras (goodies) downloads
    # - VANGOGH_NO-EXTRAS=true 
    # Uncomment (remove leading # in the line below) to allow login over insecure connection (HTTP)
    # - VANGOGH_INSECURE-COOKIES=true
    # Uncomment (remove leading # in the line below) to create a log file on every sync 
    # - VANGOGH_SYNC_DEBUG=true
    # DANGER ZONE: Please read downloads layouts documentation below!
    # Uncomment (remove leading # in the line below) to use a different downloads layout
    # Note: `flat` is default layout (downloads/slug) and `sharded` might work better for large collections (downloads/s/slug)
    # - VANGOGH_DOWNLOADS-LAYOUT=sharded
    volumes:
      # cold storage - less frequently accessed data, that can be stored on hibernating HDD.
      # hot storage - frequently accessed data, that can benefit from being stored on SSD.
      # backups (cold storage)
      - /docker/vangogh/backups:/var/lib/vangogh/backups
      # downloads (cold storage)
      - /docker/vangogh/downloads:/var/lib/vangogh/downloads
      # checksums (hot storage)
      - /docker/vangogh/checksums:/var/lib/vangogh/checksums
      # images (hot storage)
      - /docker/vangogh/images:/var/lib/vangogh/images
      # binaries (cold storage)
      - /docker/vangogh/binaries:/var/lib/vangogh/binaries
      # description_images (hot storage)
      - /docker/vangogh/description_images:/var/lib/vangogh/description_images
      # logs (cold storage)
      - /docker/vangogh/logs:/var/lib/vangogh/logs
      # metadata (hot storage)
      - /docker/vangogh/metadata:/var/lib/vangogh/metadata
      # output (hot storage)
      - /docker/vangogh:/var/lib/vangogh/output
      # sharing timezone from the host
      - /etc/localtime:/etc/localtime:ro
      # certificates
      - /etc/ssl/certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro
    ports:
      # https://en.wikipedia.org/wiki/Vincent_van_Gogh
      - "1853:1853"
    group_add:
      - users
```
- (move it to location of your choice, e.g. `/docker/vangogh` or remote server or anywhere else)
- while in the directory with that config - pull the image with `docker compose pull`
- start the service with `docker compose up -d`
- assuming everything was setup correctly - `vangogh` will now be available at this location address, port 1853 (e.g. http://localhost:1853 for a local server installation)

## Enabling login over insecure connections (http://)

By default, vangogh assumes it's operating over secure connection (https://), however vangogh itself doesn't provide this capability. It is expected admin would set this up with a reverse-proxy (e.g. [caddy](https://caddyserver.com)). In order to enable login over insecure connections - make sure to provide the following environment variable in compose.yml: `VANGOGH_INSECURE-COOKIES=true`, see example above.

Important: We don't strongly don't recommend exposing vangogh without proper secure connection setup to the Internet.

## Authentication

`vangogh` requires authentication for most content pages - check out [Authorization and user management](https://github.com/arelate/vangogh/wiki/Authorization-and-user-management).

## Host directories - Docker volumes permissions

`vangogh` Docker image is setup to run as [`nobody`](https://en.wikipedia.org/wiki/Nobody_(username)) user, following the [principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege). This might require additional setup:

1. Make sure that `compose.yml` file contains a command to add Docker container user (that is nobody) to `users` group in the container (note the example above):

```yaml
    group_add:
      - users
```

2. Make sure that `vangogh` host directories are shared with `nobody:users`. The easiest way to achieve this is with:

- `chown -R nobody:users {host/vangogh/directory}` where {host/vangogh/directory} is the host directory you've mapped in `compose.yml`, e.g. /docker/vangogh in the example above. The command will apply ownership recursively so you can pick the common top-level directory.
- `chmod -r 0775 {host/vangogh/directory}` where {host/vangogh/directory} is the same directory as described above (e.g. /docker/vangogh)

You might consider using [other ACL management solutions](https://www.osc.edu/resources/getting_started/howto/howto_manage_access_control_list_acls/howto_use_posix_acl) specific to your operating system. 