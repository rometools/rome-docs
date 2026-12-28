---
icon: lucide/download
---

# Installation

## Prerequisites

ROME requires Java 8 or higher and an [SLF4J](https://www.slf4j.org/) provider such as Logback,
which must be installed separately. Without a provider, ROME still works,
but its log output is discarded and SLF4J prints a warning.

## Install from Maven Central

ROME is published to [Maven Central][central]. We recommend installing it with a
build tool like Maven or Gradle:

[central]: https://central.sonatype.com/artifact/com.rometools/rome

{% set artifact = "rome" %}
{% include "installation.md" %}

To see ROME's log output, also add an SLF4J 2 provider, for example
[Logback](https://logback.qos.ch/). Skip this step if your application already includes one:

=== "Maven"

    ``` xml title="pom.xml"
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <!-- Last version line for Java 8. On Java 11 or higher, use 1.6.10 or later. -->
        <version>1.3.16</version>
        <scope>runtime</scope>
    </dependency>
    ```

=== "Gradle (Groovy)"

    ``` groovy title="build.gradle"
    dependencies {
        // Last version line for Java 8. On Java 11 or higher, use 1.6.10 or later.
        runtimeOnly 'ch.qos.logback:logback-classic:1.3.16'
    }
    ```

=== "Gradle (Kotlin)"

    ``` kotlin title="build.gradle.kts"
    dependencies {
        // Last version line for Java 8. On Java 11 or higher, use 1.6.10 or later.
        runtimeOnly("ch.qos.logback:logback-classic:1.3.16")
    }
    ```

If you upgrade from an older version, follow the [upgrade guides](../releases/upgrade-guides/index.md).

## Install from source

To install ROME from source, you need a JDK and [Git](https://git-scm.com/). Clone the
repository and install ROME into your local Maven repository. You don't need to install
Maven, because the included [Maven Wrapper](https://maven.apache.org/tools/wrapper/) downloads it
automatically:

=== "Windows"

    ``` powershell
    git clone https://github.com/rometools/rome.git
    cd rome
    .\mvnw.cmd install
    ```

=== "Linux/macOS"

    ``` sh
    git clone https://github.com/rometools/rome.git
    cd rome
    ./mvnw install
    ```

This installs the current development state as version `0.0.0-SNAPSHOT`. Afterwards, add
the dependency as shown above, but with this version. Gradle only finds it if
`mavenLocal()` is declared as a repository.

## Verifying the installation

The following program prints the feed types supported by the ROME JARs on your classpath.
With only the core library on the classpath, it lists the RSS and Atom feed types.
Extensions can add further types.

```java
import com.rometools.rome.feed.synd.SyndFeedImpl;
import com.rometools.rome.io.WireFeedInput;
import com.rometools.rome.io.WireFeedOutput;

public class RomeCheck {

    public static void main(String[] args) {
        System.out.println("Readable feed types:    " + WireFeedInput.getSupportedFeedTypes());
        System.out.println("Writable feed types:    " + WireFeedOutput.getSupportedFeedTypes());
        System.out.println("Convertible feed types: " + new SyndFeedImpl().getSupportedFeedTypes());
    }

}
```
