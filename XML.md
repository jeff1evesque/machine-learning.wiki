##Overview

XML is [markup language](http://en.wikipedia.org/wiki/Markup_language) used to encode data into a document.  It is both [human-readable](http://en.wikipedia.org/wiki/Human-readable_medium), and [machine-readable](http://en.wikipedia.org/wiki/Machine-readable_data).  The benefit of using this markup language, is that there are no predefined tags.  The author of a given XML document may create any tags to conform to any arbitrary structure that is logically needed.

###Sample Document

```xml
<?xml version='1.0'?>

<!-- Sample Dataset-->
<dataset>
  <entity>
    <dependent-variable>James Blonde</dependent-variable>
    <independent-variable>
      <label>SSN</label>
      <value>0034773019</value>
    </independent-variable>
    <independent-variable>
      <label>Salary</label>
      <value>88500</value>
    </independent-variable>
  </entity>

  <entity>
    <dependent-variable>Boston Powers</dependent-variable>
    <independent-variable>
      <label>SSN</label>
      <value>007000007</value>
    </independent-variable>
    <independent-variable>
      <label>Salary</label>
      <value>88500</value>
    </independent-variable>
  </entity>
</dataset>
```

###XML Declaration

An XML document may begin with an *optional* declaration. If one is used, it is important to remember that nothing may preceed the declaration, not even whitespace, or comments.

Generally, an xml declaration is as follows:

```xml
<?xml version='1.0'?>
```

where the `version` attribute, indicates the xml version being used.  Another optional attribute may be defined in the same declaration. Specifically, the `encoding` attribute indicates the encoding standard being used in the xml document:

```xml
<?xml version='1.0' encoding='UTF-8'?>
```

By default, xml standard states that all XML software must understand both `UTF-8`, and `UTF-16`.  When this attribute is not defined, the xml document defaults to `UTF-8`.

**Note:** an XML declaration is case sensitive, and cannot begin as `<?XML ..?>`.

###XML Document:

An XML document is syntactically similar to [HTML](http://en.wikipedia.org/wiki/HTML), except the latter was designed to display data (presentation).  XML on the otherhand, was designed to describe data, with a focus on what the data means. Both markup languages adhere to very similar syntax.

XML syntax requirements:

- An XML document must have exactly one root element (see above `<dataset>`)
- The root element encapsulates all other elements
- An XML element is case sensitive
- Every XML element, with an opening tag, must have a corresponding closing tag
- An opening tag, must begin with a less-than character
- A closing tag, must end with a greater-than character, followed by a slash
- XML elements may be nested