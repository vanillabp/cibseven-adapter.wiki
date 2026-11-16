## VanillaBP adapter for CIB seven

This wiki describes the CIB seven adapter of VanillaBP 2.0, the current major version. There is no
version of this adapter for VanillaBP 1.

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to
[CIB seven](https://cibseven.org), an **embedded** workflow engine. CIB seven is a fork of Camunda 7 by CIB software
GmbH: same API, same database tables, new package names. This adapter is the
[Camunda 7 adapter](https://github.com/vanillabp/camunda7-adapter/wiki) with CIB seven as the engine. Its code is made from the code of the Camunda 7 adapter, so
the wiki of the Camunda 7 adapter holds here as well. Read `cibseven` where it says `camunda7`, and `CibSeven...`
where it names a class `Camunda7...`. This page lists only what differs.

The **[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)** describes everything which
is not special to one engine: workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS migration,
and the setup on Spring Boot and Quarkus. Read it first.

1. [Getting started](#getting-started)<br>
   The one dependency per platform, and the smallest configuration which runs.
1. [What the Camunda 7 wiki says, and holds here](#what-the-camunda-7-wiki-says-and-holds-here)<br>
   The pages of the Camunda 7 adapter which describe this adapter, too.
1. [CIB seven's modeler tables](#cib-sevens-modeler-tables)<br>
   The one new key, `modeler-enabled`, and why it is `false`.
1. [Cockpit, Tasklist and Admin](#cockpit-tasklist-and-admin)<br>
   The classic web applications at `/camunda`, and the secret CIB seven's webclient needs.
1. [Engine plugins](#engine-plugins)<br>
   The CIB seven class names of SPIN, and why `camunda-xstream` does not work.
1. [Engine settings without a key](#engine-settings-without-a-key)<br>
   Where to look up which settings of CIB seven the adapter passes on, and where new ones turn up.
1. [Migrating from Camunda 7](#migrating-from-camunda-7)<br>
   One database switched over, or both engines side by side in one application.
1. [Supported CIB seven version](#supported-cib-seven-version)<br>
   Which CIB seven this adapter pins, and what your application may change.

**Coming from VanillaBP 1 on Camunda 7?** There was no CIB seven adapter in version 1. Move to the Camunda 7 adapter
of version 2 first, see
[Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1),
then to CIB seven as described [below](#migrating-from-camunda-7).

## Getting started

On Spring Boot you need one dependency:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>cibseven-adapter-spring-boot</artifactId>
  <version>2.0.0-2.2</version>
</dependency>
```

On Quarkus, VanillaBP and the adapter are both extensions:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-quarkus-integration</artifactId>
  <version>2.0.0</version>
</dependency>
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>cibseven-adapter-quarkus</artifactId>
  <version>2.0.0-2.2</version>
</dependency>
```

The `-2.2` at the end of the version is the CIB seven minor the adapter is built for. Quarkus runs in JVM mode only,
as with Camunda 7.

If CIB seven is the only engine of the application, the dependency is all it takes: the adapter id is then the
type, `cibseven`, and the BPMN files are read from `<workflow-module-id>/processes/cibseven`. To configure an
instance, give it an id and set its `type`:

```yaml
vanillabp:
  prioritized-adapters:
    - cs
  adapters:
    cs:
      type: cibseven
      history-time-to-live: P30D
```

Your BPMN models stay as they are. CIB seven reads the namespace `http://camunda.org/schema/1.0/bpmn` and the
`camunda:` attributes of a model written for Camunda 7. It has no namespace of its own.

## What the Camunda 7 wiki says, and holds here

These pages of the Camunda 7 adapter describe this adapter, too:

- [Transactional behavior](https://github.com/vanillabp/camunda7-adapter/wiki/Transactional-behavior): which operations run after your transaction committed, and
  what still answers inside it. It also says how a correlated message can wait for the workflow, see
  [A message which comes before the workflow waits for it](https://github.com/vanillabp/camunda7-adapter/wiki/Transactional-behavior#a-message-which-comes-before-the-workflow-waits-for-it).
- [Configuration](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration): every key at `vanillabp.adapters.<adapter-id>.*`. The keys are named after the
  setters of the engine configuration, and CIB seven kept all of them. One key on that page is not an adapter key:
  `message-time-to-live`. It names no adapter id. You set it for a workflow module, a workflow or a single message,
  for example `vanillabp.workflow-modules.<module>.message-time-to-live`.
  CIB seven's Spring Boot starter kept the prefix `camunda.bpm.*`, so such a key in your configuration ends the start
  here as well, and the message says what to write instead.
- [What becomes of a shared value](https://github.com/vanillabp/camunda7-adapter/wiki/What-becomes-of-a-shared-value): what the engine stores as itself, and the
  serialization format the rest needs.
- [A suspended workflow](https://github.com/vanillabp/camunda7-adapter/wiki/A-suspended-workflow): what your call and the outbox do while a process instance is
  suspended. Your call throws `io.vanillabp.spi.process.WorkflowSuspendedException`, as on Camunda 7. The engine's
  own exception is `org.cibseven.bpm.engine.SuspendedEntityInteractionException`. The section "Coming from
  version 1" there is about the Camunda 7 adapter only.
- [Deviations](https://github.com/vanillabp/camunda7-adapter/wiki/Deviations): where the adapter does not deliver what VanillaBP promises.
- [Extending the adapter](https://github.com/vanillabp/camunda7-adapter/wiki/Extending-the-adapter): for an extension running inside the engine. The interfaces are
  called `CibSevenEngineCustomizer`, `CibSevenEngineFacts` and so on, in the package `io.vanillabp.cibseven`.

## CIB seven's modeler tables

CIB seven 2.2 added a modeler and an AI chat to the engine, with tables of their own (`MOD_*` and
`CHAT_MESSAGES`). The engine switches them on by default. VanillaBP does not use them, so the adapter switches
them off:

| Key                                               | Default | What it does |
|---------------------------------------------------|---------|-------------------------------------------------------------|
| `vanillabp.adapters.<adapter-id>.modeler-enabled` | `false` | Whether the engine creates and checks the modeler's tables. |

There is only the adapter level, because the setting belongs to the engine. With `true` and a `table-prefix`, the
prefixed modeler tables have to be there, like every other table of a prefixed engine. The start says so if they
are missing.

## Cockpit, Tasklist and Admin

The optional module `cibseven-adapter-spring-boot-webapps` serves CIB seven's Cockpit, Tasklist and Admin against
the engines of the adapter, like the module of the Camunda 7 adapter does, see
[Cockpit, Tasklist and Admin](https://github.com/vanillabp/camunda7-adapter/wiki/Cockpit-Tasklist-and-Admin). The applications are at
`/camunda/app/cockpit/`, `/camunda/app/tasklist/` and `/camunda/app/admin/`. `/camunda` itself shows a page of
CIB seven and does not redirect. `camunda.bpm.webapp.application-path` does not move these applications. With CIB
seven 2.2 it moves the new webclient instead.

CIB seven's starter also brings its new webclient, at `/webapp`. **It needs a secret**, or the application does
not start: `cibseven.webclient.authentication.jwtSecret`, a base64 text of at least 155 characters. The adapter
does not make one up, because every instance of your application has to use the same one. It checks the key while
the application starts and tells you what is missing. To make a secret:

```bash
openssl rand -base64 120 | tr -d '\n'
```

```yaml
cibseven:
  webclient:
    authentication:
      jwtSecret: ${WEBCLIENT_JWT_SECRET}
```

Whether the new webclient shows the engines of VanillaBP has not been tested yet. The web applications of the
Camunda 7 adapter and of this adapter in one application are not supported: both want `/camunda`.

## Engine plugins

An engine plugin is named by its CIB seven class. For SPIN:

```yaml
vanillabp:
  adapters:
    cs:
      serialization-format: application/json
      engine-plugins:
        spin:
          plugin-class: org.cibseven.spin.plugin.impl.SpinProcessEnginePlugin
```

The dependencies are `org.cibseven.bpm:cibseven-engine-plugin-spin` and
`org.cibseven.spin:cibseven-spin-dataformat-json-jackson`. `camunda-xstream` is built against Camunda's packages
and does not run on CIB seven.

## Engine settings without a key

The adapter passes on only some settings of the engine. The file
[`client-configuration-inventory.yml`](https://github.com/vanillabp/cibseven-adapter/blob/main/client-configuration-inventory.yml)
in the repository lists all of them. For each setting it says which key of the adapter sets it, that the adapter
sets it itself, or why you do not need it. CIB seven has a few settings which Camunda 7 does not have, so this
list is not the one of the Camunda 7 adapter. You can still reach a setting without a key with an engine plugin,
see [Engine plugins](#engine-plugins).

When a new CIB seven version brings a setting which the file does not list, a check opens an issue labelled
`client-configuration` in the repository. You find these issues in the
[project of the Camunda 7 adapter and its forks](https://github.com/orgs/vanillabp/projects/3). If you need one of
these settings, say so there.

## Migrating from Camunda 7

There are two ways. Both keep your BPMN models as they are.

**In place**, the way CIB seven's manual describes in "Camunda Migration": update to Camunda 7.24 first. Then
replace the dependency of the Camunda 7 adapter by the one of this adapter, and change the `type` of the adapter id
from `camunda7` to `cibseven`. Keep the id, `data-source-name` and `table-prefix`. Replace Camunda class names in
your configuration, for example the SPIN plugin class. Run CIB seven's database upgrade scripts as its manual says.

The first start deploys no new version. Both adapters write the same source into a deployment,
`<adapter-id>:<workflow-module-id>`, so the engine finds the deployments of the Camunda 7 adapter and keeps them.
Running workflows go on where they are. The adapter counts these deployments as its own, so it does not report them
as somebody else's.

**Side by side**, with VanillaBP's migration feature: the Camunda 7 adapter keeps serving the workflows which run
on it, and new workflows start on CIB seven. List both, CIB seven first, and give them separate tables:

```yaml
vanillabp:
  prioritized-adapters:
    - cs
    - c7
  adapters:
    cs:
      type: cibseven
      data-source-name: cibsevenDataSource
    c7:
      type: camunda7
```

On the same tables the start stops with a message which names both adapter ids. Both engines use the same FEEL
library in the same version, so decisions work on both. On Quarkus, make both datasources XA datasources
(`quarkus.datasource.<name>.jdbc.transactions: xa`). Otherwise the engine on the second datasource cannot load your
workflow aggregate in its transaction.

The general picture is in [BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration)
of the VanillaBP wiki.

## Supported CIB seven version

The adapter `2.0.0-2.2` is built and tested with CIB seven 2.2.0. CIB seven publishes only its minors on Maven
Central. Its patch releases (`2.2.1` and so on) are for customers of its paid editions.

- **A patch of the same minor is fine.** It keeps the API and the database schema. Set it in your own dependency
  management, for instance with the `org.cibseven.bpm:cibseven-bom` of the patch.
- **Do not use another minor.** The adapter uses engine classes which CIB seven may change in any minor, and each
  minor needs a database upgrade. A new minor comes as a new adapter version.
