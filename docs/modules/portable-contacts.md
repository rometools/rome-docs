# Portable Contacts

The Portable Contacts module is intended to describe contact details of persons.

The draft of the specification was published in August 2008. The goal was that
applications can access the address books and friends lists of users on different
websites in a uniform way.

!!! warning "Unfinished module"

    This module can't be used. It only consists of the empty interface
    `ContactModule` and the empty class `Address`.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://portablecontacts.net/ns/1.0` |
| Package       | `com.rometools.modules.portablecontacts` |
| Specification | [Portable Contacts 1.0 Draft C](https://web.archive.org/web/20130506011855/http://www.portablecontacts.net/draft-schema.html) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | No      | No       | No       |
| Write | No       | No      | No      | No       | No       |

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<entry xmlns="http://portablecontacts.net/ns/1.0">
  <id>1</id>
  <displayName>Jane Doe</displayName>
  <name>
    <familyName>Doe</familyName>
    <givenName>Jane</givenName>
  </name>
  <emails>
    <value>jane@example.org</value>
    <type>work</type>
    <primary>true</primary>
  </emails>
  <urls>
    <value>https://example.org/</value>
    <type>work</type>
  </urls>
</entry>
```
