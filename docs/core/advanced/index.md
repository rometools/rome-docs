---
icon: lucide/brain
---

# Advanced

These pages describe the details of reading and writing feeds, how ROME works internally, how to
extend it and how to use it in special environments.

## Reading and writing

Details that matter when you read, write or convert feeds.

| Page                                          | Description                                            |
| --------------------------------------------- | ------------------------------------------------------ |
| [Date handling](date-handling.md)             | How dates are read, written and mapped between formats |
| [Encoding detection](encoding-detection.md)   | How `XmlReader` detects the character encoding         |
| [Feed type detection](feed-type-detection.md) | How ROME detects the format of a feed                  |
| [URI mapping](uri-mapping.md)                 | How the identifiers of feeds and entries are mapped    |
| [XML security](xml-security.md)               | How ROME protects against malicious feeds              |

## How ROME works

The structure of the library.

| Page                                | Description                                 |
| ----------------------------------- | ------------------------------------------- |
| [Architecture](architecture.md)     | What happens when a feed is read or written |
| [Common classes](common-classes.md) | The central classes and interfaces of ROME  |

## Extending ROME

Add your own parsers, generators, converters and modules.

| Page                                    | Description                                            |
| --------------------------------------- | ------------------------------------------------------ |
| [Bean utilities](bean-utilities.md)     | Implement `toString`, `equals`, `hashCode` and `clone` |
| [Plugin mechanism](plugin-mechanism.md) | Add or replace parsers, generators and converters      |

## Runtime environments

Use ROME with a module system.

| Page                            | Description                                        |
| ------------------------------- | -------------------------------------------------- |
| [Java modules](java-modules.md) | Use ROME in applications with a `module-info.java` |
| [OSGi](osgi.md)                 | Use ROME in OSGi containers                        |
