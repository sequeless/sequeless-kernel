# sequeless-kernel

sequeless-kernel is a Java library. It defines the identity and value types that Sequeless modules share.

The library has two modules.

- `kernel-identity` describes the caller of a request.
- `kernel-values` defines property values.

Both modules depend only on the JDK.

## Who uses it

Use this library if your Java code needs the shared identity or value types.

Other Sequeless repositories use these modules. For example, sequeless-expression returns a `Value`.

## Status

Both modules have a release. The current version of each module is 0.1.1.

See [Releases](#releases) for the release tags.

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

## Modules

The root POM lists both modules. It has no release.

```mermaid
graph LR
    root["Root POM"] -- lists --> identity["kernel-identity"]
    root -- lists --> values["kernel-values"]
    identity -- depends on --> jdk["JDK"]
    values -- depends on --> jdk
```

| Module | Contents | Depends on |
|---|---|---|
| `kernel-identity` | `Scope`, `TenantId`, `Principal` | the JDK only |
| `kernel-values` | `Value` and its eight types, `ObjectId`, `ObjectNotFoundException` | the JDK only |

Neither module depends on the other. The modules are separate because `Value` changes at a different rate from identity.

## Releases

Each module has its own release tags. Release tags use the form `<module>-vX.Y.Z`. For example, the tag `kernel-values-v0.1.1` gives version 0.1.1.

Both modules have version 0.1.1, released on 2026-11-13.

The root POM has no release tags.

## Direction

Issue #1 is the only open issue. It tracks dependency updates from Renovate.

No open issue plans a new module, an API change or a removal.

## Build

Maven reads the modules from the GitHub Packages repository at `https://maven.pkg.github.com/sequeless/*`.

Create a token that has the `read:packages` scope. Add a `github` server to your `~/.m2/settings.xml` file:

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>${env.PACKAGES_READ_TOKEN}</password>
    </server>
  </servers>
</settings>
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub user name. The password reads the token from the `PACKAGES_READ_TOKEN` environment variable.

Set the variable and run the build:

```bash
export PACKAGES_READ_TOKEN=<token with read:packages>
make verify    # ./mvnw -B verify
```

The build needs JDK 25. The libraries compile for Java release 21.

To format the code, run this command:

```bash
./mvnw -q -pl kernel-identity,kernel-values spotless:apply
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contributor workflow.

## Quick start

Consumers need Java 21 or later at runtime. They also need the settings file and token from the Build section.

1. Copy this `<repositories>` block into your POM. It matches the block in `kernel-identity/pom.xml`:

   ```xml
   <repositories>
     <repository>
       <id>github</id>
       <url>https://maven.pkg.github.com/sequeless/*</url>
       <snapshots>
         <enabled>true</enabled>
       </snapshots>
     </repository>
   </repositories>
   ```

2. Add one dependency for each module that you use. Set `<version>` to the current version, 0.1.1:

   ```xml
   <dependency>
     <groupId>org.sequeless</groupId>
     <artifactId>kernel-identity</artifactId>
     <version>0.1.1</version>
   </dependency>
   ```

   Use the same form for `kernel-values`.

3. Use the types in your code:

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

For more detail, read [Use the modules](docs/how-to/use-the-modules.md).

## Documentation

- [Use the modules](docs/how-to/use-the-modules.md) describes how to add the modules to a Maven project.
- [CONTRIBUTING.md](CONTRIBUTING.md) describes how to build the code and follow the contributor workflow.
- [PROVENANCE.md](PROVENANCE.md) describes the origin of the code.
- [docs/adr/](docs/adr/) contains the architecture decisions.
- [GLOSSARY.md](GLOSSARY.md) defines the domain terms.

## License

The Apache License 2.0 applies to the code. See [LICENSE](LICENSE).
