---
icon: lucide/arrow-left-right
---

# Convert OPML

!!! warning "Missing elements and loss of information"

    OPML 2.0 requires the attribute `text` for each outline and `type` for feeds. Add missing
    values before writing the document.

    OPML 1.0 doesn't support the owner ID, the link to the documentation or the creation date
    and categories of outlines. They are lost when converting from OPML 2.0.

To convert a document, read it with `WireFeedInput`, change its version with `setFeedType` and
write it with `WireFeedOutput`:

``` java
import com.rometools.opml.feed.opml.Opml;
import com.rometools.rome.io.WireFeedInput;
import com.rometools.rome.io.WireFeedOutput;
import com.rometools.rome.io.XmlReader;

import java.io.File;
import java.io.Writer;
import java.nio.file.Files;
import java.nio.file.Paths;

public class ConvertOpml {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("opml1.opml"))) {
            // WireFeedInput returns an Opml for OPML documents of any version
            Opml opml = (Opml) new WireFeedInput().build(reader);
            // the feed type determines the version of the written document
            opml.setFeedType("opml_2.0");

            try (Writer writer = Files.newBufferedWriter(Paths.get("opml2.opml"))) {
                new WireFeedOutput().output(opml, writer);
            }
        }
    }

}
```

Don't use `SyndFeedInput` and `SyndFeedOutput` for the conversion, because further information
is lost in the process, see
[Known issues](../help/known-issues.md#opml).

## Hierarchy in SyndFeed

`SyndFeed` has no nested entries. If you read an OPML document with `SyndFeedInput`, for example to
convert it to RSS, each outline becomes an entry in a flat list. ROME stores the hierarchy and
attributes such as `xmlUrl` as additional categories of the entries:

| Taxonomy URI                  | Name          | Description |
| ----------------------------- | ------------- | ----------- |
| `urn:rome.tree`               | `node.<id>`   | Generated ID of the outline |
| `urn:rome.tree`               | `parent.<id>` | ID of the parent outline, missing at the top level |
| `urn:rome.attribute#<name>`   | Value         | Further attribute of the outline, for example `xmlUrl` |

The categories are also written to the converted feed. In RSS 2.0, a feed within a group looks like
this:

``` xml
<item>
  <title>Example feed</title>
  <link>https://example.org/feed.xml</link>
  <category domain="urn:rome.tree">node.-154271677</category>
  <category domain="urn:rome.tree">parent.-104056862</category>
  <category domain="urn:rome.attribute#xmlUrl">https://example.org/feed.xml</category>
  <guid>https://example.org/feed.xml</guid>
</item>
```

ROME uses these categories to restore the hierarchy when the feed is converted back to OPML. If you
don't need this, remove the categories whose taxonomy URI starts with `urn:rome.` before writing the
feed.

## Error handling

The exceptions described under [Read OPML](read-opml.md#error-handling) and
[Write OPML](write-opml.md#error-handling) can occur. Missing elements in the target document
don't cause an exception.
