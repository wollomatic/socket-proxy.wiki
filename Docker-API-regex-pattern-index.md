Configuring this Docker socket proxy can be quite daunting.
It uses big scary unreadable regexp to explicitly authorize certain calls from a container to the equally unscrutable Docker API.
It is a very simple tool, but it requires prior knowledge of two different languages only spoken by computers in private digital conversations.

This document lists all these calls with an index of example patterns and reusable snippets to make configuration of this socket proxy ~~easier~~ a little bit more accessible to people who can already deal with a `docker-compose.yml` and the daring souls who play with the `.env`.

# Preamble

Calls to the [Docker Engine API](https://docs.docker.com/reference/api/engine/) take the form of a path, like an URL, to which the socket answers by sending back information and/or performing an action.
All these calls have been designed, their form is thus known and documented.
This regularity allows to write filters in the form of form of [regular expression](https://en.wikipedia.org/wiki/Regular_expression) for the socket proxy to determine which ones it should authorize or block.
When a call to the docker socket matches one of these preconfigured *reg exp*, the socket proxy authorizes it.

This example document was written using [version 1.55](https://docs.docker.com/reference/api/engine/version/v1.55/) of the Docker API documentation.
This API is often updated (see [version history](https://docs.docker.com/reference/api/engine/version-history/)) but most of its changes are not relevant to the use of this Docker socket proxy like the request body and the structure of the response.
The only changes that are within the scope of this Docker proxy's filtering features are:
- query parameters which are not covered in this example document
- the recent deprecation and planned removal of the `POST /grpc` and `POST /session` endpoints in [version 1.53](https://docs.docker.com/reference/api/engine/version-history/#v153-api-changes)

# Regular expression format

This Docker Socket Proxy uses the [Go regexp syntax](https://pkg.go.dev/regexp/syntax), which can be tested in [regex101](https://regex101.com/) by selecting the "Golang" flavor in the let side menu.
In this regexp syntax, [the forward slash character `/` is not a delimiter](https://en.wikipedia.org/wiki/Regular_expression#Delimiters) and does not need to be [escaped](https://en.wikipedia.org/wiki/Escape_character).
Delimiters for the beginning `^` and end `$` of the matched string are omitted as this [Docker Socket proxy's regex processor adds them automatically at runtime](https://github.com/wollomatic/socket-proxy#setting-up-the-allowlist-for-requests).

The following example patterns use POSIX [character classes](https://en.wikipedia.org/wiki/Regular_expression#Character_classes) for ease of human reading.
They can be replaced by shorter equivalents detailed in the snippets below.
[Other basic concepts](https://en.wikipedia.org/wiki/Regular_expression#Basic_concepts) used include parentheses are used for grouping (like in maths) and allows the use of the `?` quantifier, which means an element can be present or not.

# API call structure and snippets

Calls to the Docker API are HTTP requests in the following format: `{method} /{api-version}/{api-section}/{id-name}/{api-endpoint}?{query-parameters}`.
*E.g.* Get the `whoami` container's logs: `GET /v1.55/containers/whoaimi/logs?since=1&until=9&timestamps=true`

Each snippet includes its preceding separating character (`/` or `?`).

| Request                                                                | `{method}` | `/{api-version}`     | `/{api-section}` | `/{id-name}`       | `/{api-endpoint}` | `?{query-parameters}` |
| ---------------------------------------------------------------------- | ---------- | -------------------- | ---------------- | ------------------ | ----------------- | --------------------- |
| [POSIX regex](https://www.regular-expressions.info/posixbrackets.html) | `{method}` | `(/v[[:digit:].]+)?` | `/{api-section}` | `(/[[:word:]-.]+)` | `/{api-endpoint}` | `(\?[[:graph:]]+)?`   |
| [Shorthand regex](https://www.regular-expressions.info/shorthand.html) | `{method}` | `(/v[\d.]+)?` | `/{api-section}` | `(/[\w-.]+)` | `/{api-endpoint}` | `(\?\S+)?` |

## HTTP request method (`{method}`)

The Docker API uses 5 [HTTP request methods](https://en.wikipedia.org/wiki/HTTP#Request_methods): `GET`, `HEAD`, `POST`, `PUT` and `DELETE`.

`GET` and `HEAD` roughly correspond to read only actions and are allowed by default by other socket proxies.
Allowing [`POST`](https://en.wikipedia.org/wiki/POST_(HTTP)), `PUT` and `DELETE` enable write operations.
Other socket proxies group their use together behind the `POST=1` option.

This Docker socket proxy uses CLI parameters and environment variables to allow request methods, with the CLI parameters taking priority when both are used.

| HTTP method | CLI parameter  | Environment variable |
| ----------- | -------------- | -------------------- |
| `GET`       | `-allowGET`    | `SP_ALLOW_GET`       |
| `HEAD`      | `-allowHEAD`   | `SP_ALLOW_HEAD`      |
| `POST`      | `-allowPOST`   | `SP_ALLOW_POST`      |
| `PUT`       | `-allowPUT`    | `SP_ALLOW_PUT`       |
| `DELETE`    | `-allowDELETE` | `SP_ALLOW_DELETE`    |

This socket proxy also supports 4 other request methods: `CONNECT` (`-allowCONNECT`), `OPTIONS` (`-allowOPTIONS`), `TRACE` (`-allowTRACE`) and `PATCH` (`-allowPATCH`).
As they are not currently used by the Docker API, it is not recommended to allow any requests via these methods.
Doing so would only open to potential vulnerabilities with no usability benefit at all.

## API version (`{api-version}`)

Calls are made to a specific Docker API version, with the exceptions of `/_ping` and `/version`.
The version number uses a `v` prefix and colons as a separator, *e.g.* `v1.55`.
As this part of the request can be omitted, the snippet uses a `?`.

> [If you omit the version-prefix, the current version of the API is used. For example, calling /info is the same as calling /v1.55/info. Using the API without a version-prefix is deprecated and will be removed in a future release.](https://docs.docker.com/reference/api/engine/version/v1.55/#section/Versioning)

| [POSIX snippet](https://www.regular-expressions.info/posixbrackets.html) | [Shorthand snippet](https://www.regular-expressions.info/shorthand.html) |
| --- | --- |
| `(/v[[:digit:].]+)?` | `(/v[\d.]+)?` |

## API section (`{api-section}`)

API sections regroup endpoints and operations.
Allowing a section opens access to all its endpoints.
It is not very precise, except when the endpoint is the section (*e.g.* `/_ping` or `/version`).

Other socket proxies define their filters at this level and their configuration can be converted to matching regex using the [Socket Proxy Configuration Converter](https://socket-proxy-configurator.wollomatic.dev/).

The following snippet allows the whole section: it matches any combination of `/{id-name}`, `/{api-endpoint}` and `?{query-parameters}`.

| [POSIX snippet](https://www.regular-expressions.info/posixbrackets.html) | [Shorthand snippet](https://www.regular-expressions.info/shorthand.html) |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `/{api-section}((/\|\?)[[:graph:]]+)?`                                   | `/{api-section}((/\|\?)\S+)?`                                            |

The POSIX `[:graph:]` (visible characters) and the shorthand `\S` (non-whitespace characters) character classes are not strictly equivalent but both cover the characters expected in a URL.

## Object ID or name (`{id-name}`)

Endpoints that perform an operation on a container, network, image, service, etc. require it to be part of the request as a path parameter.
It is refered either by its ID or name.
IDs are random strings of lowercase letters and numbers while name are user-defined and follow the regex format of [`[a-zA-Z0-9][a-zA-Z0-9_.-]+`](https://docs.docker.com/reference/compose-file/services/#container_name) (lowercase and uppercase letters, numbers, plus 3 special characters: [underscore](https://en.wikipedia.org/wiki/Underscore), [colon](https://en.wikipedia.org/wiki/Colon_(punctuation)) and [hyphen](https://en.wikipedia.org/wiki/Hyphen)).

This part of the request can not be omitted if the endpoint requires it.

| [POSIX snippet](https://www.regular-expressions.info/posixbrackets.html) | [Shorthand snippet](https://www.regular-expressions.info/shorthand.html) |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `(/[[:word:]-.]+)`                                                       | `(/[\w-.]+)`                                                             |

## API endpoint (`{api-endpoint}`)

This is the actual precise request to the API.
It uses predetermined endpoints listed in Docker's documentation and in the examples below.
Allowing an endpoint means allowing only one operation, so filtering by endpoint is a more granular approach compared to allowing a whole section.

## Query parameters (`{query-parameters}`)

This is the *preciser* request.
[Query parameters](https://en.wikipedia.org/wiki/Query_string) are optional and use a `?` prefix that needs to be escaped in regex.
*E.g.* `?since=1&until=9&timestamps=true`

The API endpoint's query parameters often change with each version but "[the server will ignore any extra query parameters and request body properties](https://docs.docker.com/reference/api/engine/version/v1.55/#section/Versioning)".

| [POSIX snippet](https://www.regular-expressions.info/posixbrackets.html) | [Shorthand snippet](https://www.regular-expressions.info/shorthand.html) |
| --- | --- |
| `(\?[[:graph:]]+)?` | `(\?\S+)?` |

The POSIX `[:graph:]` (visible characters) and the shorthand `\S` (non-whitespace characters) character classes are not strictly equivalent but both cover the characters expected in a URL.

# API calls regular expressions index

| API sections (required) | `GET`                                                       | `HEAD`                                | `POST` | `PUT` | `DELETE` | Equivalent  |
| ----------------------- | ----------------------------------------------------------- | ------------------------------------- | ------ | ----- | -------- | ----------- |
| `/version`              | `-allowGET=(/v[[:digit:].]+)?/version`                      |                                       |        |       |          | `VERSION=1` |
| `/_ping`                | `-allowGET=(/v[[:digit:].]+)?/_ping`                        | `-allowHEAD=(/v[[:digit:].]+)?/_ping` |        |       |          | `PING=1`    |
| `/events`               | `-allowGET=(/v[[:digit:].]+)?/events((/\|\?)[[:graph:]]+)?` |                                       |        |       |          | `EVENTS=1`  |

| API sections (optional) | `GET`                                                             | `HEAD`                                                           | `POST`                                                           | `PUT`                                                           | `DELETE`                                                           | Equivalent                |
| ----------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------- |
| `/containers`           | `-allowGET=(/v[[:digit:].]+)?/containers((/\|\?)[[:graph:]]+)?`   | `-allowHEAD=(/v[[:digit:].]+)?/containers((/\|\?)[[:graph:]]+)?` | `-allowPOST=(/v[[:digit:].]+)?/containers((/\|\?)[[:graph:]]+)?` | `-allowPUT=(/v[[:digit:].]+)?/containers((/\|\?)[[:graph:]]+)?` | `-allowDELETE=(/v[[:digit:].]+)?/containers((/\|\?)[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |
| `/images`               | `-allowGET=(/v[[:digit:].]+)?/images((/\|\?)[[:graph:]]+)?`       | `-allowHEAD=(/v[[:digit:].]+)?/images((/\|\?)[[:graph:]]+)?`     | `-allowPOST=(/v[[:digit:].]+)?/images((/\|\?)[[:graph:]]+)?`     |                                                                 | `-allowDELETE=(/v[[:digit:].]+)?/images((/\|\?)[[:graph:]]+)?`     | `IMAGES=1` + `POST=1`     |
| `/build`                |                                                                   | `-allowPOST=(/v[[:digit:].]+)?/build((/\|\?)[[:graph:]]+)?`      |                                                                  |                                                                 |                                                                    | `BUILD=1` + `POST=1`      |
| `/commit`               |                                                                   | `-allowPOST=(/v[[:digit:].]+)?/commit((/\|\?)[[:graph:]]+)?`     |                                                                  |                                                                 |                                                                    | `COMMIT=1` + `POST=1`     |
| `/networks`             | `-allowGET=(/v[[:digit:].]+)?/networks((/\|\?)[[:graph:]]+)?`     |                                                                  | `-allowPOST=(/v[[:digit:].]+)?/networks((/\|\?)[[:graph:]]+)?`   |                                                                 | `-allowDELETE=(/v[[:digit:].]+)?/networks((/\|\?)[[:graph:]]+)?`   | `NETWORKS=1` + `POST=1`   |
| `/volumes`              | `-allowGET=(/v[[:digit:].]+)?/volumes((/\|\?)[[:graph:]]+)?`      |                                                                  | `-allowPOST=(/v[[:digit:].]+)?/volumes((/\|\?)[[:graph:]]+)?`    | `-allowPUT=(/v[[:digit:].]+)?/volumes((/\|\?)[[:graph:]]+)?`    | `-allowDELETE=(/v[[:digit:].]+)?/volumes((/\|\?)[[:graph:]]+)?`    | `VOLUMES=1` + `POST=1`    |
| `/exec`                 | `-allowGET=(/v[[:digit:].]+)?/exec((/\|\?)[[:graph:]]+)?`         |                                                                  | `-allowPOST=(/v[[:digit:].]+)?/exec((/\|\?)[[:graph:]]+)?`       |                                                                 |                                                                    | `EXEC=1` + `POST=1`       |
| `/plugins`              | `-allowGET=(/v[[:digit:].]+)?/plugins((/\|\?)[[:graph:]]+)?`      |                                                                  | `-allowPOST=(/v[[:digit:].]+)?/plugins((/\|\?)[[:graph:]]+)?`    |                                                                 | `-allowDELETE=(/v[[:digit:].]+)?/plugins((/\|\?)[[:graph:]]+)?`    | `PLUGINS=1` + `POST=1`    |
| `/info`                 | `-allowGET=(/v[[:digit:].]+)?/info`                               |                                                                  |                                                                  |                                                                 |                                                                    | `INFO=1`                  |
| `/system`               | `-allowGET=(/v[[:digit:].]+)?/system((/\|\?)[[:graph:]]+)?`       |                                                                  |                                                                  |                                                                 |                                                                    | `SYSTEM=1`                |
| `/distribution`         | `-allowGET=(/v[[:digit:].]+)?/distribution((/\|\?)[[:graph:]]+)?` |                                                                  |                                                                  |                                                                 |                                                                    | `DISTRIBUTION=1`          |

| API sections (Swarm mode only) | `GET`                                                         | `HEAD` | `POST`                                                         | `PUT` | `DELETE`                                                         | Equivalent              |
| ------------------------------ | ------------------------------------------------------------- | ------ | -------------------------------------------------------------- | ----- | ---------------------------------------------------------------- | ----------------------- |
| `/swarm`                       | `-allowGET=(/v[[:digit:].]+)?/swarm((/\|\?)[[:graph:]]+)?`    |        | `-allowPOST=(/v[[:digit:].]+)?/swarm((/\|\?)[[:graph:]]+)?`    |       |                                                                  | `SWARM=1` + `POST=1`    |
| `/nodes`                       | `-allowGET=(/v[[:digit:].]+)?/nodes((/\|\?)[[:graph:]]+)?`    |        | `-allowPOST=(/v[[:digit:].]+)?/nodes((/\|\?)[[:graph:]]+)?`    |       | `-allowDELETE=(/v[[:digit:].]+)?/nodes((/\|\?)[[:graph:]]+)?`    | `NODES=1` + `POST=1`    |
| `/services`                    | `-allowGET=(/v[[:digit:].]+)?/services((/\|\?)[[:graph:]]+)?` |        | `-allowPOST=(/v[[:digit:].]+)?/services((/\|\?)[[:graph:]]+)?` |       | `-allowDELETE=(/v[[:digit:].]+)?/services((/\|\?)[[:graph:]]+)?` | `SERVICES=1` + `POST=1` |
| `/tasks`                       | `-allowGET=(/v[[:digit:].]+)?/tasks((/\|\?)[[:graph:]]+)?`    |        |                                                                |       |                                                                  | `TASKS=1`               |
| `/configs`                     | `-allowGET=(/v[[:digit:].]+)?/configs((/\|\?)[[:graph:]]+)?`  |        | `-allowPOST=(/v[[:digit:].]+)?/configs((/\|\?)[[:graph:]]+)?`  |       | `-allowDELETE=(/v[[:digit:].]+)?/configs((/\|\?)[[:graph:]]+)?`  | `CONFIGS=1` + `POST=1`  |

| API sections (security-critical) | `GET`                                                        | `HEAD` | `POST`                                                        | `PUT` | `DELETE`                                                        | Equivalent             |
| -------------------------------- | ------------------------------------------------------------ | ------ | ------------------------------------------------------------- | ----- | --------------------------------------------------------------- | ---------------------- |
| `/auth`                          |                                                              |        | `-allowPOST=(/v[[:digit:].]+)?/auth`                          |       |                                                                 | `AUTH=1` + `POST=1`    |
| `/secrets`                       | `-allowGET=(/v[[:digit:].]+)?/secrets((/\|\?)[[:graph:]]+)?` |        | `-allowPOST=(/v[[:digit:].]+)?/secrets((/\|\?)[[:graph:]]+)?` |       | `-allowDELETE=(/v[[:digit:].]+)?/secrets((/\|\?)[[:graph:]]+)?` | `SECRETS=1` + `POST=1` |

| API sections (deprecated) | `GET` | `HEAD` | `POST`                                  | `PUT` | `DELETE` | Equivalent             |
| ------------------------- | ----- | ------ | --------------------------------------- | ----- | -------- | ---------------------- |
| `/session`                |       |        | `-allowPOST=(/v[[:digit:].]+)?/session` |       |          | `SESSION=1` + `POST=1` |

## Containers (`/containers`)

> Create and manage containers.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container) | `GET`, `HEAD`, `POST`, `DELETE`, `PUT` | `(/v[[:digit:].]+)?/containers((/\|\?)[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

## List containers (`GET /containers/json`)

> Returns a list of containers.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerList) | `GET` | `(/v[[:digit:].]+)?/containers/json(\?[[:graph:]]+)?` | `CONTAINERS=1` |

### Create a container (`POST /containers/create`)

| API version | Method | Regex | Equivalent (section) |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerCreate) | `POST` | `(/v[[:digit:].]+)?/containers/create(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Inspect a container (`GET /containers/{id}/json`)

> Return low-level information about a container.

Same as "List containers" but with a path parameter.(/[[:word:]-.]+)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerInspect) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/json(\?[[:graph:]]+)?` | `CONTAINERS=1` |

### List processes running inside a container (`GET /containers/{id}/top`)

> On Unix systems, this is done by running the `ps` command. This endpoint is not supported on Windows.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerTop) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/top(\?[[:graph:]]+)?` | `CONTAINERS=1` or `ALLOW_TOP=1` |

### Get container logs (`GET /containers/{id}/logs`)

> Get `stdout` and `stderr` logs from a container.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerLogs) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/logs(\?[[:graph:]]+)?` | `CONTAINERS=1` or `ALLOW_LOGS=1` |

### Get changes on a container’s filesystem (`GET /containers/{id}/changes`)

> Returns which files in a container's filesystem have been added, deleted, or modified.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerChanges) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/changes` | `CONTAINERS=1` or `ALLOW_CHANGES=1` |

### Export a container (`GET /containers/{id}/export`)

> Export the contents of a container as a tarball.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerExport) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/export` | `CONTAINERS=1` or `ALLOW_EXPORT=1` |

## Get container stats based on resource usage (`GET /containers/{id}/stats`)

> This endpoint returns a live stream of a container’s resource usage statistics.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerStats) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/stats(\?[[:graph:]]+)?` | `CONTAINERS=1` |

### Resize a container TTY (`POST /containers/{id}/resize`)

> Resize the TTY for a container.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerResize) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/resize(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Start a container (`POST /containers/{id}/start`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerStart) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/start(\?[[:graph:]]+)?` | `ALLOW_START=1` = `CONTAINERS=1` + `POST=1` |

### Stop a container (`POST /containers/{id}/stop`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerStop) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/stop(\?[[:graph:]]+)?` | `ALLOW_STOP=1` = `ALLOW_RESTARTS=1` = `CONTAINERS=1` + `POST=1` |

### Restart a container (`POST /containers/{id}/restart`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerRestart) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/restart(\?[[:graph:]]+)?` | `ALLOW_RESTARTS=1` = `CONTAINERS=1` + `POST=1` |

### Kill a container (`POST /containers/{id}/kill`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerKill) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/kill(\?[[:graph:]]+)?` | `ALLOW_RESTARTS=1` = `CONTAINERS=1` + `POST=1` |

### Update a container (`POST /containers/{id}/update`)

> Change various configuration options of a container without having to recreate it.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerUpdate) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/update(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Rename a container (`POST /containers/{id}/rename`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerRename) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/rename(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Pause a container (`POST /containers/{id}/pause`)

> Use the freezer cgroup to suspend all processes in a container.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerPause) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/pause` | `ALLOW_PAUSE=1` = `CONTAINERS=1` + `POST=1` |

### Unpause a container (`POST /containers/{id}/unpause`)

> Resume a container which has been paused.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerUnpause) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/unpause` | `ALLOW_UNPAUSE=1` = `CONTAINERS=1` + `POST=1` |

### Attach to a container (`POST /containers/{id}/attach`)

> Attach to a container to read its output or send it input. You can attach to the same container multiple times and you can reattach to containers that have been detached.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerAttach) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/attach(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Attach to a container via a websocket (`GET /containers/{id}/attach/ws`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerAttachWebsocket) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/attach/ws(\?[[:graph:]]+)?` | `CONTAINERS=1` |

### Wait for a container (`POST /containers/{id}/wait`)

> Block until a container stops, then returns the exit code.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerWait) | `POST` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/wait(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Remove a container (`DELETE /containers/{id}`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerDelete) | `DELETE` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

### Get information about files in a container (`HEAD /containers/{id}/archive`)

> A response header `X-Docker-Container-Path-Stat` is returned, containing a base64-encoded JSON object with some filesystem header information about the path.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerArchiveInfo) | `HEAD` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/archive(\?[[:graph:]]+)?` | `ALLOW_ARCHIVE=1` or `CONTAINERS=1` |

### Get an archive of a filesystem resource in a container (`GET /containers/{id}/archive`)

> Get a tar archive of a resource in the filesystem of container id.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerArchive) | `GET` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/archive(\?[[:graph:]]+)?` | `ALLOW_ARCHIVE=1` or `CONTAINERS=1` |

### Extract an archive of files or folders to a directory in a container (`PUT /containers/{id}/archive`)

> Upload a tar archive to be extracted to a path in the filesystem of container id. `path` parameter is asserted to be a directory. If it exists as a file, 400 error will be returned with message "not a directory".

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/PutContainerArchive) | `PUT` | `(/v[[:digit:].]+)?/containers(/[[:word:]-.]+)/archive(\?[[:graph:]]+)?` | `ALLOW_ARCHIVE=1` or `CONTAINERS=1` |

### Delete stopped containers  (`POST /containers/prune`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Container/operation/ContainerPrune) | `POST` | `(/v[[:digit:].]+)?/containers/prune(\?[[:graph:]]+)?` | `CONTAINERS=1` + `POST=1` |

## Images (`/images`, `/buid` and `/commit`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/(images\|build\|commit)((/\|\?)[[:graph:]]+)?` | `IMAGES=1` + `BUILD=1` + `COMMIT=1` + `POST=1` |

### List images (`GET /images/json`)

> Returns a list of images on the server. Note that it uses a different, smaller representation of an image than inspecting a single image.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageList) | `GET` | `(/v[[:digit:].]+)?/images/json(\?[[:graph:]]+)?` | `IMAGES=1` |

### Build an image (`POST /build`)

> Build an image from a tar archive with a `Dockerfile` in it.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageBuild) | `POST` | `(/v[[:digit:].]+)?/build(\?[[:graph:]]+)?` | `BUILD=1` + `POST=1` |

### Delete builder cache (`POST /build/prune`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/BuildPrune) | `POST` | `(/v[[:digit:].]+)?/build/prune(\?[[:graph:]]+)?` | `BUILD=1` + `POST=1` |

### Create an image (`POST /images/create`)

> Pull or import an image.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageCreate) | `POST` | `(/v[[:digit:].]+)?/images/create(\?[[:graph:]]+)?` | `IMAGES=1` + `POST=1` |

### Inspect an image (`GET /images/{name}/json`)

> Return low-level information about an image.

Same as "List images" but with a path parameter.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageInspect) | `GET` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)/json(\?[[:graph:]]+)?` | `IMAGES=1` |

### Get attestation statements for an image (`GET /images/{name}/attestations`)

> Return the in-toto attestation statements attached to the image for the given platform.


| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageAttestations) | `GET` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)/attestations(\?[[:graph:]]+)?` | `IMAGES=1` |

### Get the history of an image (`GET /images/{name}/history`)

> Return parent layers of an image.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageHistory) | `GET` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)/history(\?[[:graph:]]+)?` | `IMAGES=1` |

### Push an image (`POST /images/{name}/push`)

> Push an image to a registry.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImagePush) | `POST` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)/push(\?[[:graph:]]+)?` | `IMAGES=1` + `POST=1` |

### Tag an image (`POST /images/{name}/tag`)

> Create a tag that refers to a source image.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageTag) | `POST` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)/tag(\?[[:graph:]]+)?` | `IMAGES=1` + `POST=1` |

### Remove an image (`DELETE /images/{name}`)

> Remove an image, along with any untagged parent images that were referenced by that image.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageDelete) | `DELETE` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `IMAGES=1` + `POST=1` |

### Search images (`GET /images/search`)

> Search for an image on Docker Hub.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageSearch) | `GET` | `(/v[[:digit:].]+)?/images/search(\?[[:graph:]]+)?` | `IMAGES=1` |

### Delete unused images (`POST /images/prune`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImagePrune) | `POST` | `(/v[[:digit:].]+)?/images/prune(\?[[:graph:]]+)?` | `IMAGES=1` + `POST=1` |

### Create a new image from a container (`POST /commmit`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageCommit) | `POST` | `(/v[[:digit:].]+)?/commit(\?[[:graph:]]+)?` | `COMMIT=1` + `POST=1` |

### Export an image (`GET /images/{name}/get`)

> Get a tarball containing all images and metadata for a repository.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageGet) | `GET` | `(/v[[:digit:].]+)?/images(/[[:word:]-.]+)/get(\?[[:graph:]]+)?` | `IMAGES=1` |

### Export several images (`GET /images/get`)

> Get a tarball containing all images and metadata for several image repositories.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageGetAll) | `GET` | `(/v[[:digit:].]+)?/images/get(\?[[:graph:]]+)?` | `IMAGES=1` |

### Import images (`POST /images/load`)

> Load a set of images and tags into a repository.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Image/operation/ImageLoad) | `POST` | `(/v[[:digit:].]+)?/images/load(\?[[:graph:]]+)?` | `IMAGES=1` + `POST=1` |

## Networks (`/networks`)

> Networks are user-defined networks that containers can be attached to.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/networks((/\|\?)[[:graph:]]+)?` | `NETWORKS=1` + `POST=1` |

### List networks (`GET /networks`)

> Returns a list of networks.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkList) | `GET` | `(/v[[:digit:].]+)?/networks(\?[[:graph:]]+)?` | `NETWORKS=1` |

### Inspect a network (`GET /networks/{id}`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkInspect) | `GET` | `(/v[[:digit:].]+)?/networks(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `NETWORKS=1` |

### Remove a network (`DELETE /networks/{id}`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkDelete) | `DELETE` | `(/v[[:digit:].]+)?/networks(/[[:word:]-.]+)` | `NETWORKS=1` + `POST=1` |

### Create a network (`POST /networks/create`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkCreate) | `POST` | `(/v[[:digit:].]+)?/networks/create` | `NETWORKS=1` + `POST=1` |

### Connect a container to a network (`POST /networks/{id}/connect`)

> The network must be either a local-scoped network or a swarm-scoped network with the `attachable` option set.

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkConnect) | `POST` | `(/v[[:digit:].]+)?/networks(/[[:word:]-.]+)/connect` | `NETWORKS=1` + `POST=1` |

### Disconnect a container from a network (`POST /networks/{id}/disconnect`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkConnect) | `POST` | `(/v[[:digit:].]+)?/networks(/[[:word:]-.]+)/disconnect` | `NETWORKS=1` + `POST=1` |

### Delete unused networks (`POST /networks/prune`)

| API version | Method | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Network/operation/NetworkPrune) | `POST` | `(/v[[:digit:].]+)?/networks/prune(\?[[:graph:]]+)?` | `NETWORKS=1` + `POST=1` |

## Volumes (`/volumes`)

> Create and manage persistent storage that can be attached to containers.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume) | `GET`, `POST`, `DELETE`, `PUT` | `(/v[[:digit:].]+)?/volumes((/\|\?)[[:graph:]]+)?` | `VOLUMES=1` + `POST=1` |

### List volumes (`GET /volumes`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume/operation/VolumeList) | `GET` | `(/v[[:digit:].]+)?/volumes(\?[[:graph:]]+)?` | `VOLUMES=1` |

### Create a volume (`POST /volumes/create`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume/operation/VolumeCreate) | `POST` | `(/v[[:digit:].]+)?/volumes/create` | `VOLUMES=1` + `POST=1` |

### Inspect a volume (`GET /volumes/{name}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume/operation/VolumeInspect) | `GET` | `(/v[[:digit:].]+)?/volumes(/[[:word:]-.]+)` | `VOLUMES=1` |

### Update a volume (`PUT /volumes/{name}`)

> Valid only for Swarm cluster volumes.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume/operation/VolumeUpdate) | `PUT` | `(/v[[:digit:].]+)?/volumes(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `VOLUMES=1` + `POST=1` |

### Remove a volume (`DELETE /volumes/{name}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume/operation/VolumeDelete) | `DELETE` | `(/v[[:digit:].]+)?/volumes(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `VOLUMES=1` + `POST=1` |

### Delete unused volumes (`POST /volumes/prune`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Volume/operation/VolumePrune) | `POST` | `(/v[[:digit:].]+)?/volumes/prune(\?[[:graph:]]+)?` | `VOLUMES=1` + `POST=1` |

## Exec (`/containers` and `/exec`)

> Run new commands inside running containers.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Exec) | `GET`, `POST` | `(/v[[:digit:].]+)?/(containers\|exec)((/\|\?)[[:graph:]]+)?` | `CONTAINERS=1` + `EXEC=1` + `POST=1` |

### Create an exec instance (`POST /containers/{id}/exec`)

> Run a command inside a running container.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Exec/operation/ContainerExec) | `POST` | `(/v[[:digit:].]+)?/container(/[[:word:]-.]+)/exec` | `CONTAINERS=1` + `POST=1` |

### Start an exec instance (`POST /containers/{id}/start`)

> Starts a previously set up exec instance.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Exec/operation/ExecStart) | `POST` | `(/v[[:digit:].]+)?/container(/[[:word:]-.]+)/start` | `CONTAINERS=1` + `POST=1` |

## Resize an exec instance (`POST /exec/{id}/resize`)

> Resize the TTY session used by an exec instance.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Exec/operation/ExecResize) | `POST` | `(/v[[:digit:].]+)?/exec(/[[:word:]-.]+)/start(\?[[:graph:]]+)?` | `EXEC=1` + `POST=1` |

### Inspect an exec instance (`GET /exec/{id}/json`)

> Return low-level information about an exec instance.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Exec/operation/ExecInspect) | `GET` | `(/v[[:digit:].]+)?/exec(/[[:word:]-.]+)/json` | `EXEC=1` |

## Swarm (`/swarm`)

> Engines can be clustered together in a swarm.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm) | `GET`, `POST` | `(/v[[:digit:].]+)?/swarm((/\|\?)[[:graph:]]+)?` | `SWARM=1` + `POST=1` |

### Inspect swarm (`GET /swarm`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmInspect) | `GET` | `(/v[[:digit:].]+)?/swarm` | `SWARM=1` |

### Initialize a new swarm (`POST /swarm/init`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmInit) | `POST` | `(/v[[:digit:].]+)?/swarm/init` | `SWARM=1` + `POST=1` |

### Join an existing swarm (`POST /swarm/join`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmJoin) | `POST` | `(/v[[:digit:].]+)?/swarm/join` | `SWARM=1` + `POST=1` |

### Leave a swarm (`POST /swarm/leave`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmLeave) | `POST` | `(/v[[:digit:].]+)?/swarm/leave(\?[[:graph:]]+)?` | `SWARM=1` + `POST=1` |

### Update a swarm (`POST /swarm/update`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmUpdate) | `POST` | `(/v[[:digit:].]+)?/swarm/update(\?[[:graph:]]+)?` | `SWARM=1` + `POST=1` |

### Get the unlock key (`GET /swarm/unlockkey`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmUnlockkey) | `GET` | `(/v[[:digit:].]+)?/swarm/unlockkey` | `SWARM=1` |

### Unlock a locked manager (`POST /swarm/unlock`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm/operation/SwarmUnlock) | `POST` | `(/v[[:digit:].]+)?/swarm/unlock` | `SWARM=1` + `POST=1` |

## Nodes (`/nodes`) (Swarm mode only)

> Nodes are instances of the Engine participating in a swarm.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Swarm) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/nodes((/\|\?)[[:graph:]]+)?` | `NODES=1` + `POST=1` |

### List nodes (`GET /nodes`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Node/operation/NodeList) | `GET` | `(/v[[:digit:].]+)?/nodes(\?[[:graph:]]+)?` | `NODES=1` |

### Inspect a node (`GET /nodes/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Node/operation/NodeInspect) | `GET` | `(/v[[:digit:].]+)?/nodes(/[[:word:]-.]+)` | `NODES=1` |

### Delete a node (`DELETE /nodes/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Node/operation/NodeDelete) | `DELETE` | `(/v[[:digit:].]+)?/nodes(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `NODES=1` + `POST=1` |

### Update a node (`POST /nodes/{id}/update`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Node/operation/NodeUpdate) | `POST` | `(/v[[:digit:].]+)?/nodes(/[[:word:]-.]+)/update(\?[[:graph:]]+)?` | `NODES=1` + `POST=1` |

## Services (`/services`) (Swarm mode only)

> Services are the definitions of tasks to run on a swarm.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Service) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/services((/\|\?)[[:graph:]]+)?` | `SERVICES=1` + `POST=1` |

### List services (`GET /services`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Service/operation/ServiceList) | `GET` | `(/v[[:digit:].]+)?/services(\?[[:graph:]]+)?` | `SERVICES=1` |

### Create a service (`POST /services/create`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Service/operation/ServiceCreate) | `POST` | `(/v[[:digit:].]+)?/services/create` | `SERVICES=1` + `POST=1` |

### Inspect a service (`GET `/services/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Node/operation/NodeInspect) | `GET` | `(/v[[:digit:].]+)?/services(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `SERVICES=1` |

### Delete a service (`DELETE `/services/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Service/operation/ServiceDelete) | `DELETE` | `(/v[[:digit:].]+)?/services(/[[:word:]-.]+)` | `SERVICES=1`+ `POST=1` |

### Update a service (`POST /services/{id}/update`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Service/operation/ServiceUpdate) | `POST` | `(/v[[:digit:].]+)?/services(/[[:word:]-.]+)/update(\?[[:graph:]]+)?` | `SERVICES=1`+ `POST=1` |

### Get service logs (`GET `/services/{id}/logs`)

> Get `stdout` and `stderr` logs from a service.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Service/operation/ServiceLogs) | `GET` | `(/v[[:digit:].]+)?/services(/[[:word:]-.]+)/logs(\?[[:graph:]]+)?` | `SERVICES=1` |

## Tasks (`/tasts`) (Swarm mode only)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Task) | `GET` | `(/v[[:digit:].]+)?/tasks((/\|\?)[[:graph:]]+)?` | `TASKS=1` |

### List tasks (`GET /tasks`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Task/operation/TaskList) | `GET` | `(/v[[:digit:].]+)?/tasks(\?[[:graph:]]+)?` | `TASKS=1` |

### Inspect a task (`GET /tasks/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Task/operation/TaskInspect) | `GET` | `(/v[[:digit:].]+)?/tasks(/[[:word:]-.]+)` | `TASKS=1` |

### Get task logs (`GET `/tasks/{id}/logs`)

> Get `stdout` and `stderr` logs from a task.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Task/operation/TaskLogs) | `GET` | `(/v[[:digit:].]+)?/tasks(/[[:word:]-.]+)/logs(\?[[:graph:]]+)?` | `TASKS=1` |

## Secrets (`/secrets`) (Swarm mode only)

> Secrets are sensitive data that can be used by services.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Secret) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/secrets((/\|\?)[[:graph:]]+)?` | `SECRETS=1` + `POST=1` |

##{ List secrets (`GET /secrets`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Secret/operation/SecretList) | `GET` | `(/v[[:digit:].]+)?/secrets(\?[[:graph:]]+)?` | `SECRETS=1` |

### Create a secret (`POST /secrets/create`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Secret/operation/SecretCreate) | `POST` | `(/v[[:digit:].]+)?/secrets/create` | `SECRETS=1` + `POST=1` |

### Inspect a secret (`GET /secrets/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Secret/operation/SecretInspect) | `GET` | `(/v[[:digit:].]+)?/secrets(/[[:word:]-.]+)` | `SECRETS=1` |

### Delete a secret (`DELETE /secrets/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Secret/operation/SecretDelete) | `DELETE` | `(/v[[:digit:].]+)?/secrets(/[[:word:]-.]+)` | `SECRETS=1` + `POST=1` |

### Update a Secret (`POST /secrets/{id}/update`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Secret/operation/SecretUpdate) | `POST` | `(/v[[:digit:].]+)?/secrets(/[[:word:]-.]+)/update(\?[[:graph:]]+)?` | `SECRETS=1` + `POST=1` |

## Configs (`/configs`) (Swarm mode only)

> Configs are application configurations that can be used by services.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Config) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/configs((/\|\?)[[:graph:]]+)?` | `CONFIGS=1` + `POST=1` |

### List configs (`GET /configs`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Config/operation/ConfigList) | `GET` | `(/v[[:digit:].]+)?/configs(\?[[:graph:]]+)?` | `CONFIGS=1` |

### Create a config (`POST /configs/create`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Config/operation/ConfigCreate) | `POST` | `(/v[[:digit:].]+)?/configs/create` | `CONFIGS=1` + `POST=1` |

### Inspect a config (`GET /configs/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Config/operation/ConfigInspect) | `GET` | `(/v[[:digit:].]+)?/configs(/[[:word:]-.]+)` | `CONFIGS=1` |

### Delete a config (`DELETE /configs/{id}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Config/operation/ConfigDelete) | `DELETE` | `(/v[[:digit:].]+)?/configs(/[[:word:]-.]+)` | `CONFIGS=1` + `POST=1` |

### Update a Config (`POST /configs/{id}/update`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Config/operation/ConfigUpdate) | `POST` | `(/v[[:digit:].]+)?/configs(/[[:word:]-.]+)/update(\?[[:graph:]]+)?` | `CONFIGS=1` + `POST=1` |

## Plugins (`/plugins`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin) | `GET`, `POST`, `DELETE` | `(/v[[:digit:].]+)?/plugins((/\|\?)[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### List plugins (`GET /plugins`)

> Returns information about installed plugins.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginList) | `GET` | `(/v[[:digit:].]+)?/plugins(\?[[:graph:]]+)?` | `PLUGINS=1` |

### Get plugin privileges (`GET /plugins/privileges`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/GetPluginPrivileges) | `GET` | `(/v[[:digit:].]+)?/plugins/privileges(\?[[:graph:]]+)?` | `PLUGINS=1` |

### Install a plugin (`POST /plugins/pull`)

> Pulls and installs a plugin.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginPull) | `POST` | `(/v[[:digit:].]+)?/plugins/pull(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Inspect a plugin (`GET /plugins/{name}/json`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginInspect) | `GET` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)/json` | `PLUGINS=1` |

### Remove a plugin (`DELETE /plugins/{name}`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginDelete) | `DELETE` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Enable a plugin (`POST /plugins/{name}/enable`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginEnable) | `POST` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)/enable(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Disable a plugin (`POST /plugins/{name}/disable`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginDisable) | `POST` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)/disable(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Upgrade a plugin (`POST /plugins/{name}/upgrade`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginUpgrade) | `POST` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)/upgrade(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Create a plugin (`POST /plugins/create`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginCreate) | `POST` | `(/v[[:digit:].]+)?/plugins/create(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Push a plugin (`POST /plugins/{name}/push`)

> Push a plugin to the registry.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginPush) | `POST` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)/push(\?[[:graph:]]+)?` | `PLUGINS=1` + `POST=1` |

### Configure a plugin (`POST /plugins/{name}/set`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Plugin/operation/PluginSet) | `POST` | `(/v[[:digit:].]+)?/plugins(/[[:word:]-.]+)/set` | `PLUGINS=1` + `POST=1` |

## System (`/auth`, `/info`, `/version`, `/_ping`, `/events`, `/system`)

### Check auth configuration (`POST /auth`)

> Validate credentials for a registry and, if available, get an identity token for accessing the registry without password.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemAuth) | `POST` | `(/v[[:digit:].]+)?/auth` | `AUTH=1` + `POST=1` |

### Get system information (`GET /info`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemAuth) | `GET` | `(/v[[:digit:].]+)?/info` | `INFO=1` |

### Get version (`GET /version`)

> Returns the version of Docker that is running and various information about the system that Docker is running on.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemAuth) | `GET` | `(/v[[:digit:].]+)?/version` | `VERSION=1` |

### Ping (`GET /_ping` & `HEAD /_ping`)

> This is a dummy endpoint you can use to test if the server is accessible.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55 (`GET`)](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemPing) & [v1.55 (`HEAD`)](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemPingHead) | `GET`, `HEAD` | `(/v[[:digit:].]+)?/_ping` | `PING=1` |

### Monitor events (`GET /events`)

> Stream real-time events from the server.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemEvents) | `GET` | `(/v[[:digit:].]+)?/events(\?[[:graph:]]+)?` | `EVENTS=1` |

### Get data usage information (`GET /system/df`)

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/System/operation/SystemDataUsage) | `GET` | `(/v[[:digit:].]+)?/system/df(\?[[:graph:]]+)?` | `SYSTEM=1` |

## Distribution (`/distribution`)

### Get image information from the registry (`GET /distribution/{name}/json`)

> Return image digest and platform information by contacting the registry.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Distribution/operation/DistributionInspect) | `GET` | `(/v[[:digit:].]+)?/distribution(/[[:word:]-.]+)/json` | `DISTRIBUTION=1` |

## DEPRECATED: Session (`/session`)

> [v1.53](https://docs.docker.com/reference/api/engine/version-history/#v153-api-changes): This endpoint is deprecated and will be removed in a future version. 

### DEPRECATED: Initialize interactive session (`POST /session`)

> Start a new interactive session with a server.

| API version | Methods | Regex | Equivalent |
| --- | --- | --- | --- |
| [v1.55](https://docs.docker.com/reference/api/engine/version/v1.55/#tag/Session/operation/Session) | `POST` | `(/v[[:digit:].]+)?/session` | `SESSION=1` + `POST=1` |
