# Activity Streams

The Activity Streams module is intended to describe activities in social networks,
for example that a person has posted a photo.

The specification was published in February 2011 by developers from several
companies, among others Google and Microsoft. Atom itself has no elements for the
details of an activity, for example who did what with which object.

!!! warning "Unfinished module"

    This module can't be used. ROME contains classes for activities and objects, but
    neither a parser nor a generator, and some methods throw an
    `UnsupportedOperationException`.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://activitystrea.ms/spec/1.0/` |
| Package       | `com.rometools.modules.activitystreams` |
| Specification | [Atom Activity Streams 1.0](https://activitystrea.ms/specs/atom/1.0/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | No      | No       | No       |
| Write | No       | No      | No      | No       | No       |

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom" xmlns:activity="http://activitystrea.ms/spec/1.0/">
  <title>Example feed</title>
  <link rel="alternate" href="https://example.org/" />
  <id>https://example.org/</id>
  <updated>2026-01-05T09:00:00Z</updated>
  <entry>
    <title>Jane Doe posted a photo</title>
    <link rel="alternate" type="text/html" href="https://example.org/activities/1" />
    <author>
      <name>Jane Doe</name>
    </author>
    <id>https://example.org/activities/1</id>
    <updated>2026-01-05T09:00:00Z</updated>
    <published>2026-01-05T09:00:00Z</published>
    <activity:verb>post</activity:verb>
    <activity:object>
      <id>https://example.org/photos/1</id>
      <title>My first photo</title>
      <published>2026-01-05T09:00:00Z</published>
      <link rel="alternate" type="text/html" href="https://example.org/photos/1" />
      <activity:object-type>photo</activity:object-type>
    </activity:object>
  </entry>
</feed>
```
