---
icon: lucide/puzzle
---

# Create a module

If ROME has no module for an extension, you can write one yourself. This page shows how
to do it for an extension that adds the difficulty and the ingredients of a recipe to the
entries of a feed:

``` xml
<item>
  <title>Pancakes</title>
  <recipe:difficulty>easy</recipe:difficulty>
  <recipe:ingredient>Flour</recipe:ingredient>
  <recipe:ingredient>Milk</recipe:ingredient>
</item>
```

A module consists of the following parts:

| Part                               | Task |
| ---------------------------------- | ---- |
| [Interface](#interface)            | Defines the URI and the properties of the module |
| [Implementation](#implementation)  | Stores the data |
| [Parser](#parser)                  | Reads the data from the XML |
| [Generator](#generator)            | Writes the data to the XML |
| [Registration](#registration)      | Tells ROME for which feed formats the module is used |

If you only want to read or only want to write the extension, you can omit the generator or
the parser.

## Interface

The interface extends `Module`. The URI is the namespace of the extension:

``` java
package org.example.recipe;

import com.rometools.rome.feed.module.Module;

import java.util.List;

public interface RecipeModule extends Module {

    String URI = "https://example.org/recipe/1.0";

    String getDifficulty();

    void setDifficulty(String difficulty);

    List<String> getIngredients();

    void setIngredients(List<String> ingredients);

}
```

## Implementation

The implementation extends `ModuleImpl`, which provides `getUri`, `equals`, `hashCode`,
`toString` and `clone`:

``` java
package org.example.recipe;

import com.rometools.rome.feed.CopyFrom;
import com.rometools.rome.feed.module.ModuleImpl;

import java.util.ArrayList;
import java.util.List;

public class RecipeModuleImpl extends ModuleImpl implements RecipeModule {

    private static final long serialVersionUID = 1L;

    private String difficulty;
    private List<String> ingredients;

    public RecipeModuleImpl() {
        super(RecipeModule.class, RecipeModule.URI);
    }

    @Override
    public String getDifficulty() {
        return difficulty;
    }

    @Override
    public void setDifficulty(String difficulty) {
        this.difficulty = difficulty;
    }

    @Override
    public List<String> getIngredients() {
        // lists are never null in ROME
        if (ingredients == null) {
            ingredients = new ArrayList<>();
        }
        return ingredients;
    }

    @Override
    public void setIngredients(List<String> ingredients) {
        this.ingredients = ingredients;
    }

    @Override
    public Class<? extends CopyFrom> getInterface() {
        return RecipeModule.class;
    }

    @Override
    public void copyFrom(CopyFrom obj) {
        RecipeModule source = (RecipeModule) obj;
        setDifficulty(source.getDifficulty());
        // the copy must not share mutable values such as lists or dates
        setIngredients(new ArrayList<>(source.getIngredients()));
    }

}
```

ROME clones modules when it converts a feed. The class therefore needs a public constructor
without parameters and a public getter and setter for each property.

## Parser

The parser receives the XML element of the feed or entry and returns the module:

``` java
package org.example.recipe;

import com.rometools.rome.feed.module.Module;
import com.rometools.rome.io.ModuleParser;

import org.jdom2.Element;
import org.jdom2.Namespace;

import java.util.Locale;

public class RecipeModuleParser implements ModuleParser {

    // the prefix can differ from the one in the feed, only the URI is compared
    private static final Namespace NAMESPACE = Namespace.getNamespace("recipe", RecipeModule.URI);

    @Override
    public String getNamespaceUri() {
        return RecipeModule.URI;
    }

    @Override
    public Module parse(Element element, Locale locale) {
        RecipeModule recipe = new RecipeModuleImpl();
        boolean found = false;

        Element difficulty = element.getChild("difficulty", NAMESPACE);
        if (difficulty != null) {
            recipe.setDifficulty(difficulty.getTextTrim());
            found = true;
        }

        for (Element ingredient : element.getChildren("ingredient", NAMESPACE)) {
            recipe.getIngredients().add(ingredient.getTextTrim());
            found = true;
        }

        // do not add an empty module to the feed or entry
        return found ? recipe : null;
    }

}
```

!!! tip "Dates"

    To read dates in the W3C format, for example `2026-01-05T09:00:00Z`, use
    `DateParser.parseW3CDateTime(text, locale)`. It returns `null` if the date is invalid. In the
    generator, use `DateParser.formatW3CDateTime(date, Locale.US)`. For dates in the format of
    RSS, use `parseRFC822` and `formatRFC822`.

    `DateParser` is part of the package `com.rometools.rome.io.impl`, which is not a stable API
    and not exported in OSGi.

## Generator

The generator adds the data of the module to the XML element of the feed or entry:

``` java
package org.example.recipe;

import com.rometools.rome.feed.module.Module;
import com.rometools.rome.io.ModuleGenerator;

import org.jdom2.Element;
import org.jdom2.Namespace;

import java.util.Collections;
import java.util.Set;

public class RecipeModuleGenerator implements ModuleGenerator {

    private static final Namespace NAMESPACE = Namespace.getNamespace("recipe", RecipeModule.URI);

    @Override
    public String getNamespaceUri() {
        return RecipeModule.URI;
    }

    @Override
    public Set<Namespace> getNamespaces() {
        // declared once on the root element of the feed
        return Collections.singleton(NAMESPACE);
    }

    @Override
    public void generate(Module module, Element element) {
        RecipeModule recipe = (RecipeModule) module;

        if (recipe.getDifficulty() != null) {
            element.addContent(createElement("difficulty", recipe.getDifficulty()));
        }

        for (String ingredient : recipe.getIngredients()) {
            element.addContent(createElement("ingredient", ingredient));
        }
    }

    private Element createElement(String name, String value) {
        return new Element(name, NAMESPACE).setText(value);
    }

}
```

!!! warning "Don't store data in fields"

    ROME shares the parser and the generator between all threads. Don't store data of a feed
    or entry in their fields.

## Registration

Create the following file in your project to use the module for the entries of RSS 2.0 and
Atom 1.0 feeds:

``` properties title="src/main/resources/rome.properties"
rss_2.0.item.ModuleParser.classes=org.example.recipe.RecipeModuleParser
rss_2.0.item.ModuleGenerator.classes=org.example.recipe.RecipeModuleGenerator
atom_1.0.item.ModuleParser.classes=org.example.recipe.RecipeModuleParser
atom_1.0.item.ModuleGenerator.classes=org.example.recipe.RecipeModuleGenerator
```

The module is only used for the registered formats and levels:

- **Formats:** The [feed types](../core/feed-formats/index.md#overview) of all formats can be
  used. To also read RSS 2.0 feeds with the namespace `http://backend.userland.com/rss2`,
  register the parser for `rss_2.0wNS` as well.
- **Levels:** Use `item` for entries, `feed` for the feed itself and `person` for authors and
  contributors in Atom 1.0.

See [Plugin mechanism](../core/advanced/plugin-mechanism.md) for details, for example how to
replace an existing module.

!!! info "GraalVM"

    ROME creates the parser, the generator and the implementation by reflection. In a native
    image, you have to register these classes for reflection.

!!! info "OSGi"

    In OSGi containers, ROME doesn't find the `rome.properties` and the classes of your bundle
    automatically, see [OSGi](../core/advanced/osgi.md#plugins-and-class-loaders).

## Usage

The module is used like any other module:

=== "Read"

    ``` java
    package org.example.recipe;

    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadRecipe {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    RecipeModule recipe = (RecipeModule) entry.getModule(RecipeModule.URI);
                    if (recipe != null) {
                        System.out.println(recipe.getDifficulty());
                        System.out.println(recipe.getIngredients());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    package org.example.recipe;

    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    import java.io.Writer;
    import java.nio.file.Files;
    import java.nio.file.Paths;
    import java.util.Collections;
    import java.util.Date;

    public class WriteRecipe {

        public static void main(String[] args) throws Exception {
            RecipeModule recipe = new RecipeModuleImpl();
            recipe.setDifficulty("easy");
            recipe.getIngredients().add("Flour");
            recipe.getIngredients().add("Milk");

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/pancakes");
            entry.setTitle("Pancakes");
            entry.setLink("https://example.org/pancakes");
            entry.setPublishedDate(new Date());
            entry.getModules().add(recipe);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("Recipes from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:recipe="https://example.org/recipe/1.0" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>Recipes from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <item>
          <title>Pancakes</title>
          <link>https://example.org/pancakes</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/pancakes</guid>
          <recipe:difficulty>easy</recipe:difficulty>
          <recipe:ingredient>Flour</recipe:ingredient>
          <recipe:ingredient>Milk</recipe:ingredient>
        </item>
      </channel>
    </rss>
    ```
