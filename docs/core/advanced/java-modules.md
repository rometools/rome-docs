# Java modules

You only need this page if your application is a Java module, which means that it contains a
`module-info.java`. If it runs on the class path, there is nothing to configure.

ROME's JARs are not full Java modules (they have no `module-info.class`), but they declare
automatic module names:

| Artifact | Module name |
| --- | --- |
| `rome` | `com.rometools.rome` |
| `rome-modules` | `com.rometools.rome.modules` |
| `rome-opml` | `com.rometools.rome.opml` |
| `rome-utils` | `com.rometools.rome.utils` |

## Module descriptor

Add the following modules to the descriptor of your application:

``` java title="module-info.java"
module org.example.app {
    requires com.rometools.rome;
    requires java.xml;
    requires org.slf4j;
}
```

- `java.xml` contains classes that are used in ROME's API, for example `org.w3c.dom.Document`.
  Without it, code that reads feeds may not compile.
- `org.slf4j` is used by ROME internally. Automatic modules can't declare which modules they need,
  so your application has to do it. Without it, ROME throws a
  `NoClassDefFoundError: org/slf4j/LoggerFactory`.

If you use `rome-modules` or `rome-opml`, add their modules as well.

## Custom plugins

If your module contains [plugins](plugin-mechanism.md) or [custom modules](../../modules/custom-modules.md),
ROME must be able to access their classes. Open or export their packages:

``` java title="module-info.java" hl_lines="5 7"
module org.example.app {
    requires com.rometools.rome;
    requires java.xml;
    requires org.slf4j;
    requires org.jdom2;

    opens org.example.plugin;
}
```

`org.jdom2` is required because plugins use classes of JDOM, for example `Element`. If the package
is neither opened nor exported, ROME can't create the plugins and fails with an
`IllegalAccessException`, which is wrapped in another exception.

Put your `rome.properties` at the root of your JAR. Resources at the root of a named module are not
encapsulated, so ROME can read them. ROME also finds the `rome.properties` files of other JARs on
the class path or module path.
