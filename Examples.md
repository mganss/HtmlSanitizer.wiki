### EX1: Allowing `mailto:` links

By default, only URIs that begin with `http` or `https` are allowed. This means that markup containing mailto links will have their URIs stripped when sanitized. To avoid this, add `mailto` as an allowed scheme:

```
sanitizer.AllowedSchemes.Add("mailto");
```

### EX2: Allowing data URIs

By default, only URIs that begin with `http` or `https` are allowed. This means that markup containing data-URI links will have their URIs stripped when sanitized. To avoid this, add `data` as an allowed scheme:

```
sanitizer.AllowedSchemes.Add("data");
```

### EX3 Replacing the default formatter

The default render mode for sanitized markup is HTML, which means void tags will be normalized to their non-self-closing version. If you require XML-style void tags, use an XhtmlMarkupFormatter:

```
sanitizer.Sanitize("<p>This image is self-closing: <img src=\"some-image.png\" /></p>", XhtmlMarkupFormatter.Instance);
```