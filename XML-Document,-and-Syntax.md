##XML Markup

XML is [markup language](http://en.wikipedia.org/wiki/Markup_language) used to encode data into a document.  It is both [human-readable](http://en.wikipedia.org/wiki/Human-readable_medium), and [machine-readable](http://en.wikipedia.org/wiki/Machine-readable_data).  The benefit of using this markup language, is that there are no predefined tags.  The author of a given XML document may create any tags to conform to any arbitrary structure that is logically needed.

###Sample Document

```xml
<?xml version='1.0'?>

<!-- Sample CSV Dataset-->
<entity>
  <dependent-variable>dep-var-1</dependent-variable>
  <independent-variable>
    <label>SSN</label>
    <value>0034773019</value>
  </independent-variable>
  <independent-variable>
    <label>Salary</label>
    <value>88500</value>
  </independent-variable>
</entity>
```

###XML Declaration

The following are optional rules:

- An XML document may contain an *optional* declaration, `<?xml version='1.0'?>`, with the `version` being used.
- The same xml declaration may define the attribute `encoding='UTF-8'`. Current XML standard states that all XML software must understand both `UTF-8`, and `UTF-16`. XML documents default to `UTF-8`, if not specified.

The following are strict rules:

- XML declaration is case sensitive, and cannot begin as `<?XML ..?>`.
- An XML element is case sensitive.
- When using an XML declaration, nothing may preceed it, not even whitespace, or comments.
- An XML element must begin with a less-than character, and end with a greater-than character.
- Tags are used to mark the start, and end of an element within the XML document.
- A closing tab is similar to an opening tag. However, a slash is immediately succeeds the less-than character.
- An XML element may be nested. However, every opened element, must subsequently be closed in the document.