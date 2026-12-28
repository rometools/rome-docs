# Bean utilities

The ROME beans (`SyndFeedImpl`, `Channel`, `Entry`, module implementations and so on) do not
implement `toString`, `equals`, `hashCode` and `clone` by hand. They delegate to a few helper
classes in the package `com.rometools.rome.feed.impl`, which work by introspection on the bean
properties.

You can use these helpers in your own beans, for example in a
[custom module](../../modules/custom-modules.md).

!!! warning "Not a stable API"

    The classes in `com.rometools.rome.feed.impl` are implementation classes. They are not part
    of ROME's stable public API and can change in a minor release. The package is exported in
    OSGi, so you can use it there.

## Overview

| Class | Purpose |
| --- | --- |
| `BeanIntrospector` | Finds the properties of a bean class or interface |
| `CloneableBean` | Creates a deep copy of a bean, for implementing `clone` |
| `CopyFromHelper` | Copies properties between implementations of the same interface, for implementing `CopyFrom.copyFrom` |
| `EqualsBean` | Compares two beans property by property and calculates hash codes, for implementing `equals` and `hashCode` |
| `ToStringBean` | Prints all properties of a bean, including nested beans, for implementing `toString` |

A property is a pair of a public getter (`getX()` or `isX()` for `boolean`) and, for cloning
and copying, a public setter. Introspection uses the class you pass as `beanClass`. Pass the
interface or class that defines the properties you want to consider.

## Example

``` java
import java.io.Serializable;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Date;
import java.util.List;

import com.rometools.rome.feed.impl.CloneableBean;
import com.rometools.rome.feed.impl.EqualsBean;
import com.rometools.rome.feed.impl.ToStringBean;

public class Bookmark implements Cloneable, Serializable {

    private static final long serialVersionUID = 1L;

    private String title;
    private Date created;
    private List<String> tags;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

    public Date getCreated() { return created; }
    public void setCreated(Date created) { this.created = created; }

    public List<String> getTags() {
        if (tags == null) {
            tags = new ArrayList<String>();
        }
        return tags;
    }
    public void setTags(List<String> tags) { this.tags = tags; }

    @Override
    public Object clone() throws CloneNotSupportedException {
        return CloneableBean.beanClone(this, Collections.<String>emptySet());
    }

    @Override
    public boolean equals(Object other) {
        return EqualsBean.beanEquals(Bookmark.class, this, other);
    }

    @Override
    public int hashCode() {
        return EqualsBean.beanHashCode(this);
    }

    @Override
    public String toString() {
        return ToStringBean.toString(Bookmark.class, this);
    }
}
```

Usage:

``` java
import java.util.Date;

public class BookmarkExample {

    public static void main(String[] args) throws Exception {
        Bookmark bookmark = new Bookmark();
        bookmark.setTitle("ROME");
        bookmark.setCreated(new Date(0));
        bookmark.getTags().add("java");

        Bookmark copy = (Bookmark) bookmark.clone();

        System.out.println(bookmark);
        System.out.println(bookmark.equals(copy)); // true
        System.out.println(bookmark.getTags() == copy.getTags()); // false: deep copy
    }

}
```

Output of `toString()` (the date is printed in the JVM's time zone):

``` text
Bookmark.created=Thu Jan 01 01:00:00 CET 1970
Bookmark.title=ROME
Bookmark.tags[0]=java
```

## `BeanIntrospector`

`BeanIntrospector` finds the bean properties of a class or interface. Unlike
`java.beans.Introspector`, it also follows the hierarchy of interfaces, which is needed to find
the properties of interfaces such as `SyndFeed`. It returns
`com.rometools.rome.feed.impl.PropertyDescriptor` objects with the property name, getter and
setter. Results are cached per class.

## `CloneableBean`

`CloneableBean.beanClone(obj, ignoreProperties)` creates a deep copy:

1. It creates a new instance with the public no-argument constructor of `obj.getClass()`.
2. For every property with a getter **and** a setter that is not listed in `ignoreProperties`,
   it reads the value, clones it and sets it on the copy.

Values are cloned as follows:

| Value | Clone |
| --- | --- |
| `null` | not set |
| `String`, wrapper types (`Integer`, `Boolean` ...) | same instance (immutable) |
| Arrays | new array, elements cloned |
| `Collection`, `Map` | new instance of the same class, elements cloned |
| Other `Cloneable` objects with a public `clone()` method (for example `Date`) | `clone()` |
| Anything else | `CloneNotSupportedException` |

Use `ignoreProperties` for properties that are derived from other properties. `SyndFeedImpl`,
for example, ignores `publishedDate`, `author`, `copyright`, `categories` and `language`,
because they are stored in the Dublin Core module, which is cloned with the other modules.

## The CopyFrom interface

`com.rometools.rome.feed.CopyFrom` lets you copy data between different implementations of the
same interface, for example from your own `SyndFeed` implementation into a `SyndFeedImpl`:

``` java
public interface CopyFrom {
    Class<? extends CopyFrom> getInterface();
    void copyFrom(CopyFrom obj);
}
```

`getInterface()` returns the interface that defines the properties to copy, such as
`SyndFeed.class` or `DCModule.class`. ROME uses it in two places:

- `SyndFeedImpl`, `SyndEntryImpl` and other Synd classes implement `copyFrom` with
  `CopyFromHelper`. For feeds and entries, some properties are lost. Use `clone` to copy them
  completely, see [Known issues](../../help/known-issues.md#syndfeed-copyfrom-does-not-copy-all-properties).
- Modules must implement `CopyFrom`. ROME copies (clones) every module during the conversion
  between `WireFeed` and `SyndFeed`. `ModuleImpl` does not implement `getInterface()` and
  `copyFrom()` for you. See
  [Custom modules](../../modules/custom-modules.md#implementation).

`CopyFromHelper` is configured with the interface and two maps:

- property name to the type of the property (or of its elements, for collections)
- interface to the implementation class that is created when a value of that interface is copied

It copies only the properties listed in the first map. Values that implement `CopyFrom` are
copied into a new instance of the implementation from the second map (or of the value's own
class) with `copyFrom`.

## `EqualsBean`

`EqualsBean.beanEquals(beanClass, obj1, obj2)` returns `true` if:

- both objects are `null`, or
- `obj2` is an instance of `beanClass` and every property defined by `beanClass` (every public
  getter) has equal values in both objects. Arrays are compared element by element; other values
  with `equals`.

`EqualsBean.beanHashCode(obj)` returns `obj.toString().hashCode()`. This is consistent with
`beanEquals` only if `toString` is implemented with `ToStringBean`, as in the example above.

Both methods call every getter, so they are relatively slow for large feeds.

## `ToStringBean`

`ToStringBean.toString` prints one line per property in the form `prefix.property=value`. The
prefix is the simple class name of the object. Lists and arrays are printed with an index
(`tags[0]`), maps with the key (`map[key]`). Nested beans that use `ToStringBean` themselves are
printed with the full path as prefix, for example `SyndFeedImpl.entries[0].title=...`.

The order of the properties is the order returned by the introspection and is not guaranteed.
