# almond-jackson

[![Build Status](https://github.com/almond-sh/almond-jackson/actions/workflows/ci.yml/badge.svg)](https://github.com/almond-sh/almond-jackson/actions/workflows/ci.yml?query=branch%3Amain)

[Jackson](https://github.com/FasterXML/jackson)-based extensions for the
[Almond](https://almond.sh) Scala Jupyter kernel API: serialize arbitrary Scala and Java values to
JSON with Jackson (via [jackson-module-scala](https://github.com/FasterXML/jackson-module-scala))
and send them to the Jupyter front-end as display data or execute reply payloads.

Published as `sh.almond::json-api-jackson` for Scala 2.12, 2.13, and 3. This module used to live
in the [almond](https://github.com/almond-sh/almond) repository up to Almond 0.15.0.

## Quick start

Load `json-api-jackson` in an Almond notebook with a
[`//> using dep`](https://almond.sh/docs/api-ammonite#load-dependencies) directive at the top of a
cell, then import `AlmondJackson.Extensions`:

```scala
//> using dep sh.almond::json-api-jackson:_

import almond.api.AlmondJackson.Extensions._

case class Data(foo: String, ok: Boolean)
val data = Seq(Data("thing", true), Data("other", false))

publish.displayData("application/json", data)
```

- The double colon (`::`) selects the artifact matching the kernel's Scala binary version (`2.12`,
  `2.13`, or `3`).
- The `_` version stands for the default `json-api-jackson` version configured by the Almond
  kernel. A specific version (such as `0.15.0`) can be passed instead.
- `//> using dep` directives must appear at the beginning of a cell, before any code, and make the
  dependency available in that same cell.

## Features

Importing `almond.api.AlmondJackson.Extensions._` (or `import almond.api.AlmondJackson.Extensions.*`
in Scala 3) adds Jackson-backed extension methods to:

- `almond.interpreter.api.OutputHandler` — available in notebook cells as `publish` (or
  `kernel.publish`)
- `almond.interpreter.api.DisplayData` — Almond's multi-MIME display container

Out of the box, serialization uses a Jackson `JsonMapper` configured with `DefaultScalaModule` and
`ClassTagExtensions`, supporting Scala case classes, collections, `Map`s, `Option`s, and standard
Java objects.

### Display a JSON value (`publish.displayData`)

Serialize any value to JSON and push it directly to the front-end under a single MIME type (such
as `"application/json"` or a custom JSON MIME type like `"application/vnd.vegalite.v5+json"`):

```scala
publish.displayData("application/json", data)
```

### Add JSON entries to `DisplayData` (`DisplayData.addJson`)

Attach a Jackson-serialized value to a `DisplayData` instance so it can be combined with other MIME
types (such as a `"text/plain"` or `"text/html"` fallback), metadata, or a display ID for updating
the output later:

```scala
import almond.interpreter.api.DisplayData

publish.display(
  DisplayData()
    .add("text/plain", "Some data")
    .addJson("application/json", Map("count" -> data.length, "values" -> data))
)
```

### Display multiple MIME types at once (`publish.displayDataObject`)

Push a map-like object (a Scala or Java `Map`, or any object Jackson serializes as a JSON object)
whose keys are MIME types and whose values are serialized to JSON by Jackson:

```scala
publish.displayDataObject(
  Map(
    "application/json"                 -> Map("first" -> data.head),
    "application/vnd.almond.test+json" -> Seq(1, 2, 3)
  )
)
```

### Add execute reply payloads (`publish.addPayloadObject`)

Serialize a value to JSON and attach it as a payload on the Jupyter `execute_reply` message for the
currently running cell (for example, `set_next_input`, `page`, or custom front-end payloads):

```scala
publish.addPayloadObject(
  Map("source" -> "set_next_input", "text" -> "val next = 42", "replace" -> false)
)
```

### Customizing the Jackson `JsonMapper`

By default, all extension methods use `AlmondJackson.defaultMapper()`, initialized via
`AlmondJackson.createDefaultMapper()`. You can customize Jackson serialization either per call or
globally:

- **Per call**: every extension method (`displayData`, `displayDataObject`, `addJson`,
  `addPayloadObject`) has an overload taking a `com.fasterxml.jackson.databind.json.JsonMapper` as
  its last argument.
- **Globally**: call `AlmondJackson.setDefaultMapper(mapper)` to replace the default mapper used by
  all subsequent calls.

```scala
import almond.api.AlmondJackson
import com.fasterxml.jackson.databind.{PropertyNamingStrategies, SerializationFeature}
import com.fasterxml.jackson.databind.json.JsonMapper
import com.fasterxml.jackson.module.scala.{ClassTagExtensions, DefaultScalaModule}

val customMapper = JsonMapper.builder()
  .addModule(DefaultScalaModule)
  .propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE)
  .enable(SerializationFeature.INDENT_OUTPUT)
  .build() :: ClassTagExtensions

// Use for a single call
publish.displayData("application/json", data, customMapper)

// Or set as the default mapper for all extension methods
AlmondJackson.setDefaultMapper(customMapper)
```

### API summary

| Target | Method | Description |
|--------|--------|-------------|
| `OutputHandler` (`publish`) | `displayData(mimeType, data[, mapper])` | Serialize `data` to JSON and display it under `mimeType`. |
| `OutputHandler` (`publish`) | `displayDataObject(data[, mapper])` | Serialize a map-like object (MIME type → value) and display all entries. |
| `OutputHandler` (`publish`) | `addPayloadObject(payload[, mapper])` | Serialize `payload` to JSON and attach it to the cell's `execute_reply`. |
| `DisplayData` | `addJson(mimeType, value[, mapper])` | Return a new `DisplayData` with `value` serialized to JSON under `mimeType`. |
| `AlmondJackson` | `createDefaultMapper()` | Create a new default `JsonMapper` (`DefaultScalaModule` + `ClassTagExtensions`). |
| `AlmondJackson` | `defaultMapper()` | Return the current default `JsonMapper` used by extension methods. |
| `AlmondJackson` | `setDefaultMapper(mapper)` | Set the default `JsonMapper` used by extension methods (thread-safe). |

## Compatibility

- **Scala versions**: built once per binary Scala version (`2.12`, `2.13`, `3`), with the oldest
  Scala version Almond kernels support for each (`2.12.8`, `2.13.3`, `3.3.8`), and targeting JVM 8,
  so each artifact can be used from all later Scala versions in that series.
- **Almond versions**: depends on the oldest Almond API version (`0.15.0`) that provides what it
  needs, so it can be used alongside any later Almond version.
- **Binary compatibility**: checked with MiMa against previous releases back to `0.14.2`.

## Building

```text
$ ./mill __.compile
$ ./mill __.mimaReportBinaryIssues
$ ./mill __.publishLocal
```

Code formatting is checked in CI with `scalafmt --check`.

## Examples

The example notebooks under `examples/notebooks/scala-<binary Scala version>` (for
[Scala 2.12](examples/notebooks/scala-2.12/jackson-displays.ipynb),
[Scala 2.13](examples/notebooks/scala-2.13/jackson-displays.ipynb), and
[Scala 3](examples/notebooks/scala-3/jackson-displays.ipynb)) are run by:

```text
$ ./mill examples.test
```

This runs them with released Almond kernels (see `almondVersion` in
[examples/package.mill](examples/package.mill)), loading the `json-api-jackson` built from this
repository, and compares their outputs with the committed notebooks. Run:

```text
$ ALMOND_JACKSON_UPDATE_EXAMPLES=1 ./mill examples.test
```

to write updated outputs back to the notebooks instead.

Jupyter runs from the environment described by [examples/pyproject.toml](examples/pyproject.toml),
with exact versions pinned in [examples/uv.lock](examples/uv.lock). It is managed with
[uv](https://docs.astral.sh/uv/), which the build downloads automatically so nothing needs to be
installed beforehand. To update the pinned Python versions, run `uv lock --upgrade` from
`examples`.

## Releasing

Pushing a `v*` tag uploads a release to Maven Central, to be published from the Central Portal.
Every push to `main` publishes a snapshot, whose version is derived from the latest `v*` tag (or
from `0.15.0`, the last version published from the almond repository, if there is none). Artifacts
are also mirrored to GitHub Packages on a best-effort basis.

## License

BSD 3-Clause License — see [LICENSE](LICENSE).
