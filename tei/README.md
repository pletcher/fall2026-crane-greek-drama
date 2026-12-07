# TEI XML

Put your TEI XML files here (any directory layout -- salpinx scans this
directory recursively). Each file salpinx should paginate needs a
`citeStructure` declared in its header:

```xml
<encodingDesc>
  <refsDecl n="CTS" xml:id="CTS">
    <citeStructure unit="book" delim="" match="tei:div[@type='book']" use="@n" n="chunk">
      <citeStructure unit="line" delim="." match="tei:l" use="@n" />
    </citeStructure>
  </refsDecl>
</encodingDesc>
```

and a base CTS URN on the body:

```xml
<text>
  <body xml:base="urn:cts:greekLit:tlg0012.tlg001.perseus-grc2">
    ...
  </body>
</text>
```

- `n="chunk"` marks which level becomes one page (`book`, above). Finer
  levels (`line`) stay addressable within a page, for anchoring commentary.
- A file with no `citeStructure`/`xml:base` still parses, but salpinx skips
  it when building pages and prints a warning -- fix the file, or ignore the
  warning if you don't need that file paginated yet.
