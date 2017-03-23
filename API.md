## **Type:** HtmlSanitizer

### **Namespace:** Ganss.XSS

### **Interfaces:** [IHtmlSanitizer](IHtmlSanitizer.html)

Cleans HTML documents and fragments from constructs that can lead to [XSS attacks](https://en.wikipedia.org/wiki/Cross-site_scripting).

XSS attacks can occur at several levels within an HTML document or fragment:

*   HTML Tags (e.g. the <script> tag)
*   HTML attributes (e.g. the "onload" attribute)
*   CSS styles (url property values)
*   malformed HTML or HTML that exploits parser bugs in specific browsers

The HtmlSanitizer class addresses all of these possible attack vectors by using a sophisticated HTML parser ([AngleSharp](https://github.com/AngleSharp/AngleSharp)).

In order to facilitate different use cases, HtmlSanitizer can be customized at the levels mentioned above:

*   You can specify the allowed HTML tags through the property [AllowedTags](HtmlSanitizer.html#AllowedTags). All other tags will be stripped.
*   You can specify the allowed HTML attributes through the property [AllowedAttributes](HtmlSanitizer.html#AllowedAttributes). All other attributes will be stripped.
*   You can specify the allowed CSS property names through the property [AllowedCssProperties](HtmlSanitizer.html#AllowedCssProperties). All other styles will be stripped.
*   You can specify the allowed URI schemes through the property [AllowedSchemes](HtmlSanitizer.html#AllowedSchemes). All other URIs will be stripped.
*   You can specify the HTML attributes that contain URIs (such as "src", "href" etc.) through the property [UriAttributes](HtmlSanitizer.html#UriAttributes).

#### Example:

```
var sanitizer = new HtmlSanitizer();
var html = @"<script>alert('xss')</script><div onload="" alert('xss')"" style="" background-color: test"">Test<img src="" test.gif"" style="" background-image: url(javascript:alert('xss')); margin: 10px""></div>";
var sanitized = sanitizer.Sanitize(html, "http://www.example.com");
// -> "<div style="background-color: test">Test<img style="margin: 10px" src="http://www.example.com/test.gif"></div>"
```

##### Key

*   i = instance
*   s = static

### Events

| Name | Description |
| --- | --- |
| [PostProcessNode(PostProcessNodeEventArgs)](HtmlSanitizer.html#PostProcessNode) | Occurs for every node after sanitizing. |
| [RemovingTag(RemovingTagEventArgs)](HtmlSanitizer.html#RemovingTag) | Occurs before a tag is removed. |
| [RemovingAttribute(RemovingAttributeEventArgs)](HtmlSanitizer.html#RemovingAttribute) | Occurs before an attribute is removed. |
| [RemovingStyle(RemovingStyleEventArgs)](HtmlSanitizer.html#RemovingStyle) | Occurs before a style is removed. |
| [RemovingAtRule(RemovingAtRuleEventArgs)](HtmlSanitizer.html#RemovingAtRule) | Occurs before an at-rule is removed. |
| [RemovingComment(RemovingCommentEventArgs)](HtmlSanitizer.html#RemovingComment) | Occurs before a comment is removed. |

### Methods

| | Name | Description |
| --- | --- | --- |
| i | [Sanitize(String)](HtmlSanitizer.html#Sanitize) | Sanitizes the specified HTML body fragment. If a document is given, only the body part will be returned. |
| i | [Sanitize(String, String)](HtmlSanitizer.html#Sanitize) | Sanitizes the specified HTML body fragment. If a document is given, only the body part will be returned. Relative URLs will be resolved against the `baseUrl` parameter. |
| i | [Sanitize(String, String, IMarkupFormatter)](HtmlSanitizer.html#Sanitize) | Sanitizes the specified HTML body fragment. If a document is given, only the body part will be returned. Relative URLs will be resolved against the `baseUrl` parameter. Sanitized output will be formatted using the `outputFormatter` parameter. |
| i | [SanitizeDocument(String)](HtmlSanitizer.html#SanitizeDocument) | Sanitizes the specified HTML document. Even if only a fragment is given, a whole document will be returned. |
| i | [SanitizeDocument(String, String)](HtmlSanitizer.html#SanitizeDocument) | Sanitizes the specified HTML document. Even if only a fragment is given, a whole document will be returned. Relative URLs will be resolved against the `baseUrl` parameter. |
| i | [SanitizeDocument(String, String, IMarkupFormatter)](HtmlSanitizer.html#SanitizeDocument) | Sanitizes the specified HTML document. Even if only a fragment is given, a whole document will be returned. Relative URLs will be resolved against the `baseUrl` parameter. Sanitized output will be formatted using the `outputFormatter` parameter. |

### Properties

| | Name | Description |
| --- | --- | --- |
| | [AllowDataAttributes](HtmlSanitizer.html#AllowDataAttributes) | Gets or sets a boolean value for allowing all HTML5 data attributes (the attributes prefixed with `data-`) |
| | [AllowedAtRules](HtmlSanitizer.html#AllowedAtRules) | Gets or sets the allowed CSS at-rules such as "@media" and "@font-face". |
| | [AllowedAttributes](HtmlSanitizer.html#AllowedAttributes) | Gets or sets the allowed HTML attributes such as "href" and "alt". |
| | [AllowedCssProperties](HtmlSanitizer.html#AllowedCssProperties) | Gets or sets the allowed CSS properties such as "font" and "margin". |
| | [AllowedSchemes](HtmlSanitizer.html#AllowedSchemes) | Gets or sets the allowed HTTP schemes such as "http" and "https". |
| | [AllowedTags](HtmlSanitizer.html#AllowedTags) | Gets or sets the allowed HTML tag names such as "a" and "div". |
| | [DefaultHtmlParserFactory](HtmlSanitizer.html#DefaultHtmlParserFactory) | Gets or sets the default `Func` object that creates the parser used for parsing the input. |
| | [DefaultKeepChildNodes](HtmlSanitizer.html#DefaultKeepChildNodes) | Gets or sets the default value indicating whether to keep child nodes of elements that are removed. Default is `false`. |
| | [DefaultOutputFormatter](HtmlSanitizer.html#DefaultOutputFormatter) | Gets or sets the default `IMarkupFormatter` object used for generating output. Default is [Instance](HtmlFormatter.html#Instance). |
| | [DisallowCssPropertyValue](HtmlSanitizer.html#DisallowCssPropertyValue) | Gets or sets a regex that must not match for legal CSS property values. |
| | [HtmlParserFactory](HtmlSanitizer.html#HtmlParserFactory) | Gets or sets the `Func` object the creates the parser used for parsing the input. |
| | [KeepChildNodes](HtmlSanitizer.html#KeepChildNodes) | Gets or sets a value indicating whether to keep child nodes of elements that are removed. Default is [DefaultKeepChildNodes](HtmlSanitizer.html#DefaultKeepChildNodes). |
| | [OutputFormatter](HtmlSanitizer.html#OutputFormatter) | Gets or sets the `IMarkupFormatter` object used for generating output. Default is [DefaultOutputFormatter](HtmlSanitizer.html#DefaultOutputFormatter). |
| | [UriAttributes](HtmlSanitizer.html#UriAttributes) | Gets or sets the HTML attributes that can contain a URI such as "href". |

### Fields

| | Name | Description |
| --- | --- | --- |
| | [DefaultAllowedAtRules](HtmlSanitizer.html#DefaultAllowedAtRules) | The default allowed CSS at-rules. |
| | [DefaultAllowedSchemes](HtmlSanitizer.html#DefaultAllowedSchemes) | The default allowed URI schemes. |
| | [DefaultAllowedTags](HtmlSanitizer.html#DefaultAllowedTags) | The default allowed HTML tag names. |
| | [DefaultAllowedAttributes](HtmlSanitizer.html#DefaultAllowedAttributes) | The default allowed HTML attributes. |
| | [DefaultUriAttributes](HtmlSanitizer.html#DefaultUriAttributes) | The default URI attributes. |
| | [DefaultAllowedCssProperties](HtmlSanitizer.html#DefaultAllowedCssProperties) | The default allowed CSS properties. |
| | [DefaultDisallowedCssPropertyValue](HtmlSanitizer.html#DefaultDisallowedCssPropertyValue) | The default regex for disallowed CSS property values. |