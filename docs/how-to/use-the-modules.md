# Use the modules

This guide describes how to add the kernel modules to a Maven project.

## Requirements

- Your project needs Java 21 or later.
- The modules compile for Java release 21.
- You need read access to the GitHub Packages repository that contains the modules.

## Declare the repository

Copy this `<repositories>` block into your POM. The repository identifier is `github`. The `<snapshots>` element matches `kernel-identity/pom.xml`.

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

Add a server with identifier `github` to your `settings.xml` file. Set the username to your GitHub user name. The token needs the `read:packages` scope. See [CONTRIBUTING.md](../../CONTRIBUTING.md) for more detail.

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>${env.GITHUB_PACKAGES_TOKEN}</password>
    </server>
  </servers>
</settings>
```

The password reads the token from the `GITHUB_PACKAGES_TOKEN` environment variable. Set the variable before you run Maven.

## Add the dependencies

Add one dependency for each module that you use.

```xml
<dependency>
  <groupId>org.sequeless</groupId>
  <artifactId>kernel-identity</artifactId>
  <version>0.1.1</version>
</dependency>
```

Use the same form for `kernel-values`. Replace 0.1.1 with the current version of each module. Release tags use the form `<module>-vX.Y.Z`. See [Status](../../README.md#status) in the README.

## Parent POM

The modules use the parent POM `sequeless-build-parent` version 0.1.3. Maven finds the parent POM in the same repository.

## Use a module

The example uses both modules.

```java
import org.sequeless.kernel.identity.Principal;
import org.sequeless.kernel.identity.Scope;
import org.sequeless.kernel.identity.TenantId;
import org.sequeless.kernel.values.ObjectId;
import org.sequeless.kernel.values.Value;

public class Example {
    public static void main(String[] args) {
        Scope scope = new Scope(TenantId.DEFAULT, Principal.ANONYMOUS);
        ObjectId identifier = ObjectId.random();
        Value name = Value.text("sample");
        System.out.println(scope + " " + identifier + " " + name);
    }
}
```

The example prints the scope, the identifier and the value.
