---
icon: lucide/brain
---

# Advanced

These pages explain how ROME works internally and how to extend it. You don't need them to
read, write or convert feeds.

| Page                                          | Description                                                   |
| --------------------------------------------- | ------------------------------------------------------------- |
| [Architecture](architecture.md)               | What happens when a feed is read or written                   |
| [Bean utilities](bean-utilities.md)           | Implement `toString`, `equals`, `hashCode` and `clone`        |
| [Common classes](common-classes.md)           | The central classes and interfaces of ROME                    |
| [Date handling](date-handling.md)             | How dates are read, written and mapped between formats        |
| [Encoding detection](encoding-detection.md)   | How `XmlReader` detects the character encoding                |
| [Feed type detection](feed-type-detection.md) | How ROME detects the format of a feed                         |
| [Java modules](java-modules.md)               | Use ROME in applications with a `module-info.java`            |
| [OSGi](osgi.md)                               | Use ROME in OSGi containers                                   |
| [Plugin mechanism](plugin-mechanism.md)       | Add or replace parsers, generators and converters             |
| [URI mapping](uri-mapping.md)                 | How the identifiers of feeds and entries are mapped           |
| [XML security](xml-security.md)               | How ROME protects against malicious feeds                     |
