=== "Maven"

    ``` xml title="pom.xml"
    <dependency>
        <groupId>com.rometools</groupId>
        <artifactId>{{ artifact }}</artifactId>
        <version>{{ rome_version }}</version>
    </dependency>
    ```

=== "Gradle (Groovy)"

    ``` groovy title="build.gradle"
    dependencies {
        implementation 'com.rometools:{{ artifact }}:{{ rome_version }}'
    }
    ```

=== "Gradle (Kotlin)"

    ``` kotlin title="build.gradle.kts"
    dependencies {
        implementation("com.rometools:{{ artifact }}:{{ rome_version }}")
    }
    ```
