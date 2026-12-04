# sequeless-kernel

sequeless-kernel is a Java library. It defines the identity and value types that Sequeless modules share.

## Use it

Use this library if your Java code needs the shared identity or value types. Your project needs Java 21 or later.

Add one dependency for each module that you use. Set `<version>` to the version listed in [Status](#status):

```xml
<dependency>
  <groupId>org.sequeless</groupId>
  <artifactId>kernel-identity</artifactId>
  <version>VERSION</version>
</dependency>
```

Use the same form for `kernel-values`. Maven reads both modules from GitHub Packages at `https://maven.pkg.github.com/sequeless/*`. The [Use the modules](docs/how-to/use-the-modules.md) guide shows the `<repositories>` block and the `settings.xml` entry that Maven needs.

Use the types in your code:

```java
import java.util.Set;
import org.sequeless.kernel.identity.Principal;
import org.sequeless.kernel.identity.Scope;
import org.sequeless.kernel.identity.TenantId;
import org.sequeless.kernel.values.ObjectId;
import org.sequeless.kernel.values.Value;

public class Example {
    public static void main(String[] args) {
        Principal caller = new Principal("caller-42", Set.of("editor"));
        Scope scope = new Scope(TenantId.DEFAULT, caller);
        ObjectId identifier = ObjectId.random();
        Value name = Value.text("sample");
        System.out.println(scope + " " + identifier + " " + name);
    }
}
```

The example prints the scope, the identifier and the value.

## Modules

The root POM lists both modules. It has no release.

| Module | Purpose |
|---|---|
| [`kernel-identity`](kernel-identity/) | Describes the caller of a request with `Scope`, `TenantId` and `Principal`. Depends only on the JDK. |
| [`kernel-values`](kernel-values/) | Defines property values with `Value` and its eight types, plus `ObjectId` and `ObjectNotFoundException`. Depends only on the JDK. |

```mermaid
graph LR
    root["Root POM"] -- lists --> identity["kernel-identity"]
    root -- lists --> values["kernel-values"]
    identity -- depends on --> jdk["JDK"]
    values -- depends on --> jdk
```

Neither module depends on the other. The modules are separate because `Value` changes at a different rate from identity.

## Public contracts

The table lists the public types in each module.

| Type | Module | Contract |
|---|---|---|
| `Scope` | `kernel-identity` | `record Scope(TenantId tenantId, Principal principal)` |
| `Principal` | `kernel-identity` | `record Principal(String id, Set<String> roles)`, constant `ANONYMOUS` with id `anonymous` |
| `TenantId` | `kernel-identity` | `record TenantId(String value)`, constant `DEFAULT` with value `default` |
| `Value` | `kernel-values` | `public sealed interface Value`, factories `text`, `integer`, `decimal`, `bool`, `dateTime`, `date`, `ref`, `list` |
| `TextValue`, `IntegerValue`, `DecimalValue`, `BoolValue`, `DateTimeValue`, `DateValue`, `ReferenceValue`, `ListValue` | `kernel-values` | Permitted implementations of `Value` |
| `ObjectId` | `kernel-values` | `record ObjectId(UUID value)`, methods `random()` and `parse(String)` |
| `ObjectNotFoundException` | `kernel-values` | `public final class ObjectNotFoundException extends RuntimeException`, method `objectId()` |

Only the eight types in `kernel-values` can implement `Value`.

`ListValue` and `Principal` copy their collections when you create them. Later changes to the original collection do not change the copy.

The diagram shows the eight types that implement `Value`.

```mermaid
classDiagram
    class Value {
        <<interface>>
    }
    class TextValue
    class IntegerValue
    class DecimalValue
    class BoolValue
    class DateTimeValue
    class DateValue
    class ReferenceValue
    class ListValue
    class ObjectId
    Value <|.. TextValue
    Value <|.. IntegerValue
    Value <|.. DecimalValue
    Value <|.. BoolValue
    Value <|.. DateTimeValue
    Value <|.. DateValue
    Value <|.. ReferenceValue
    Value <|.. ListValue
    ReferenceValue --> ObjectId
    ListValue --> Value
    note for Value "Sealed. Permits TextValue, IntegerValue, DecimalValue, BoolValue, DateTimeValue, DateValue, ReferenceValue and ListValue"
```

## Status

Both modules are pre-1.0, and both have a release.

- `kernel-identity`: 0.1.1
- `kernel-values`: 0.1.1

The versions come from `.release-please-manifest.json`. Each module has its own release tags, in the form `<module>-vX.Y.Z`. For example, the tag `kernel-values-v0.1.1` gives version 0.1.1. Both modules were released on 2026-11-13. The root POM has no release tags.

The artifacts are published to GitHub Packages.

Issue #1 is the only open issue. It is the Renovate Dependency Dashboard. No open issue plans a new module, an API change or a removal.

## Build and test

Prerequisites:

- JDK 25. The libraries compile for Java release 21.
- The Maven wrapper (`./mvnw`) is committed. You need no local Maven install.
- A GitHub token with the `read:packages` scope. Export it as `GITHUB_PACKAGES_TOKEN` before you build. See [Use the modules](docs/how-to/use-the-modules.md) for the `github` server entry in `settings.xml`.

Run the first command to build and verify the repo. The second command formats the code.

```bash
make verify    # ./mvnw -B verify
./mvnw -q -pl kernel-identity,kernel-values spotless:apply
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contributor workflow.

## Documentation

- [Use the modules](docs/how-to/use-the-modules.md) describes how to add the modules to a Maven project.
- [CONTRIBUTING.md](CONTRIBUTING.md) describes how to build the code and follow the contributor workflow.
- [PROVENANCE.md](PROVENANCE.md) describes the origin of the code.
- [docs/adr/](docs/adr/) contains the architecture decisions.
- [GLOSSARY.md](GLOSSARY.md) defines the domain terms.

## Related repositories

- `sequeless-build`: hosts the parent POM, the reusable CI and release workflows, and the Renovate preset that this repo uses.
- `sequeless-expression`: uses `kernel-values`. Its `ExpressionPort` returns a `Value`.
- `sequeless-ontology`: uses `kernel-identity` and `kernel-values`.
- `sequeless-store`: uses `kernel-identity` and `kernel-values`.
- `sequeless-query`: uses `kernel-identity` and `kernel-values`.
- `sequeless-knowledge`: uses `kernel-identity` and `kernel-values`.
- `sequeless-automation`: uses `kernel-identity` and `kernel-values`.
- `sequeless-prototype`: the source of the code in this repo. Its `sequeless-app` module uses both modules.

## License

The Apache License 2.0 applies to the code. See [LICENSE](LICENSE).
