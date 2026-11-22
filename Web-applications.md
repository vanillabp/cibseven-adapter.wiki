CIB seven has web applications which let you look into a running engine and work on user tasks. This page says
which of them VanillaBP serves and how you switch them on. If you only want a UI for your engines, add one
dependency and set a secret, as shown in [The webclient](#the-webclient). That is the default, and most
applications need nothing else.

What people often need on top: the classic **Cockpit, Tasklist and Admin** at `/camunda`, which VanillaBP 1 served
on Camunda 7. CIB seven 3.0 deprecated them, so they are in a module of their own. See
[The classic web applications](#the-classic-web-applications).

1. [The two kinds of web applications](#the-two-kinds-of-web-applications)<br>
   The new webclient and the classic ones, and the key which chooses between them.
1. [The webclient](#the-webclient)<br>
   The default, at `/webapp`, and the secret it needs.
1. [The classic web applications](#the-classic-web-applications)<br>
   Cockpit, Tasklist and Admin at `/camunda`: the module, the key and what CIB seven says about them.
1. [Paths](#paths)<br>
   Which key moves which web applications. One of them moved something else with Camunda 7.
1. [Logging in](#logging-in)<br>
   The administrator the module can create for you.
1. [Configuration keys](#configuration-keys)<br>
   All keys of this page.

## The two kinds of web applications

CIB seven 3.0 has two kinds of web applications:

- The **webclient** is CIB seven's new UI. It is at `/webapp`. It shows process instances, incidents and user
  tasks, and it can complete a task.
- The **classic web applications** are Cockpit, Tasklist and Admin, the UI of Camunda 7. They are at `/camunda`.
  CIB seven deprecated them with 3.0 and ships their UI only in an older release.

The key `vanillabp.webapps.ui` chooses which of them your application serves. It holds for the whole application,
not for one adapter id, because each kind shows every engine of the application anyway.

| Value                 | What is served                                                | Modules you need                              |
|-----------------------|---------------------------------------------------------------|-----------------------------------------------|
| `webclient` (default) | the webclient at `/webapp`                                    | `cibseven-adapter-spring-boot-webapps`        |
| `legacy`              | Cockpit, Tasklist and Admin at `/camunda`                     | `cibseven-adapter-spring-boot-webapps-legacy` |
| `both`                | the webclient at `/webapp` and the classic ones at `/camunda` | `cibseven-adapter-spring-boot-webapps-legacy` |

The module `cibseven-adapter-spring-boot-webapps-legacy` brings `cibseven-adapter-spring-boot-webapps` with it, so
for `legacy` and `both` the one dependency is enough.

```mermaid
flowchart LR
  ui{"vanillabp.webapps.ui"}
  ui -->|"webclient (default)"| wc["webclient<br>/webapp"]
  ui -->|both| wc
  ui -->|both| classic["Cockpit, Tasklist, Admin<br>/camunda"]
  ui -->|legacy| classic
  classic -.->|needs| module["cibseven-adapter-spring-boot-webapps-legacy"]
```

The web applications run on **Spring Boot only**. There are none on Quarkus, as with Camunda 7.

## The webclient

Add the module:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>cibseven-adapter-spring-boot-webapps</artifactId>
  <version>2.0.0-3.0</version>
</dependency>
```

The webclient is then at **`/webapp`**, and it offers every engine VanillaBP built for a `cibseven` adapter id. You
choose the engine when you log in. The webclient talks to the engines inside your application. It needs no engine
REST API.

**The webclient needs a secret**, or the application does not start. It signs its login tokens with
`cibseven.webclient.authentication.jwtSecret`, a base64 text of at least 155 characters. The module does not make
one up, because every instance of your application has to use the same one. It checks the key while the
application starts, and the message says what is missing. To make a secret:

```bash
openssl rand -base64 120 | tr -d '\n'
```

Keep it with the other secrets of your application, not in the sources:

```yaml
cibseven:
  webclient:
    authentication:
      jwtSecret: ${WEBCLIENT_JWT_SECRET}
```

The module switches off the engine auto-configuration of CIB seven's starter, because VanillaBP owns the engines.
So `camunda.bpm.enabled` is `false` by default. If you set it to `true`, the start ends with a message which says
why.

## The classic web applications

Cockpit, Tasklist and Admin are in a module of their own. Add it in place of `cibseven-adapter-spring-boot-webapps`:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>cibseven-adapter-spring-boot-webapps-legacy</artifactId>
  <version>2.0.0-3.0</version>
</dependency>
```

Then choose them:

```yaml
vanillabp:
  webapps:
    ui: legacy   # or: both
```

The applications are at `/camunda/app/cockpit/`, `/camunda/app/tasklist/` and `/camunda/app/admin/`. The engine
name is part of the URL. VanillaBP names an
engine after its adapter id, so for the id `cibseven` Cockpit is at

```
http://localhost:8080/camunda/app/cockpit/vanillabp-cibseven-cibseven/
```

With several adapter ids, all engines appear in the engine switcher of the web applications.

What `both` means: the webclient and the classic web applications run next to each other, on the same engines.
Each has its own login. With `both` the webclient needs its secret. With `legacy` it does not run, so it needs no
secret.

Three things happen when the key and the module do not fit:

- `legacy` or `both` **without the module**: the start ends. The message names the module and links to this page.
- The module is there, and the key is `webclient` or not set: the classic web applications **stay off**. A line in
  the startup log says how to switch them on.
- The key is set, but neither module is there: the start ends, because nothing reads the key.

**CIB seven deprecated the classic web applications.** CIB seven 3.0 still ships a starter for them, but their UI
files exist only in CIB seven 2.2. The module carries a copy of these files. When CIB seven drops the classic web
applications, this module goes as well. Plan to move to the webclient.

## Paths

Each kind of web applications has its own key for its path:

| Key                                          | Default    | What it moves               |
|----------------------------------------------|------------|-----------------------------|
| `camunda.bpm.webapp.application-path`        | `/webapp`  | the webclient               |
| `camunda.bpm.webapp.legacy-application-path` | `/camunda` | Cockpit, Tasklist and Admin |

**Coming from Camunda 7?** With Camunda 7, `camunda.bpm.webapp.application-path` moved Cockpit, Tasklist and
Admin. With CIB seven it moves the webclient. If your configuration has this key, the webclient moves to that path,
and the classic web applications stay at `/camunda`. Rename the key to `legacy-application-path` to move the
classic ones.

## Logging in

The web applications need a user of the engine. If your application has no identity provider yet, the module can
create an administrator from the configuration:

```yaml
vanillabp:
  adapters:
    cibseven:
      webapps:
        admin-user:
          id: demo
          password: demo
          first-name: Demo
          last-name: User
```

On the first start, the module creates the user if it does not exist yet and makes it a member of `camunda-admin`.
That group gets every permission on everything the engine knows. A line in the startup log says so. The same user
logs in to the webclient and to the classic web applications.

If you leave `admin-user` out, the module creates nobody. Use that for an application which manages its own users,
for example through the identity service of the engine or an LDAP plugin. The classic web applications then open
their setup wizard until a member of `camunda-admin` exists.

## Configuration keys

| Key                                                             | Default     | Meaning                                                                          |
|-----------------------------------------------------------------|-------------|----------------------------------------------------------------------------------|
| `vanillabp.webapps.ui`                                          | `webclient` | `webclient`, `legacy` or `both`, see [above](#the-two-kinds-of-web-applications) |
| `vanillabp.adapters.<adapter-id>.webapps.enabled`               | `true`      | Whether the web applications serve the engine of this adapter id                 |
| `vanillabp.adapters.<adapter-id>.webapps.admin-user.id`         | none        | The administrator to create on startup. Without it nobody is created             |
| `vanillabp.adapters.<adapter-id>.webapps.admin-user.password`   | none        | Its password. Required as soon as an id is given. It is never logged             |
| `vanillabp.adapters.<adapter-id>.webapps.admin-user.first-name` | none        | Shown in the web applications                                                    |
| `vanillabp.adapters.<adapter-id>.webapps.admin-user.last-name`  | none        | Shown in the web applications                                                    |
| `vanillabp.adapters.<adapter-id>.webapps.admin-user.email`      | none        | Shown in the web applications                                                    |
| `cibseven.webclient.authentication.jwtSecret`                   | none        | The secret of the webclient, see [The webclient](#the-webclient)                 |
| `camunda.bpm.webapp.application-path`                           | `/webapp`   | The path of the webclient                                                        |
| `camunda.bpm.webapp.legacy-application-path`                    | `/camunda`  | The path of Cockpit, Tasklist and Admin                                          |

The web applications of the Camunda 7 adapter and of this adapter in one application are not supported: both
read `camunda.bpm.*`, and both want `/camunda`.
