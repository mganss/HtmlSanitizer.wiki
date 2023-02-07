#### How can I intercept or change how my content is sanitized?

**HtmlSanitizer** raises a number of events prior to performing its sanitizing actions, all of which can be overridden by your own delegates. See the [Hooks/Events](Hooks) topic for the available events.

You can change the tags, attributes, etc. that are allowed by setting the relevent option on your instance of **HtmlSanitizer**. See the [Options](Options) topic for a breakdown of the various allowed values.

**Please note:** HtmlSanitizer is _allowlist-based_, rather than _blocklist-based_. That means that anything **not** included in the allowed values will be stripped.

#### Why is the format of the sanitized markup different than the input format (e.g. close tags)?

The default formatter outputs markup as HTML, which does not use self-closing tags. You can override that behavior by using the [XhtmlMarkupFormatter](https://github.com/AngleSharp/AngleSharp/blob/master/src/AngleSharp/Xhtml/XhtmlMarkupFormatter.cs), which will output XML-compliant HTML (i.e. self-closing tags).

#### Why is the AngleSharp dependency pinned to a version less than the head revision?

To put it simply, AngleSharp constantly introduces breaking changes in their API (see #78, #76 , #68, #64 and #53, for example). In order to keep **HtmlSanitizer** stable, we pin our dependency to a known "good" version.

#### Can I sanitize markup other than HTML (see e.g. #91, #103), like XML or MathML?

Strictly speaking, **yes**. **HtmlSanitizer** is optimized for HTML, though, so you're likely going to have to use some post-processing to get the correct output for other markup syntaxes. You'll also need to configure the [AllowedTags and AllowedAttributes options](Options) for the tags and attributes your markup files can contain.

#### Does HtmlSanitizer support dependency injection?

Yes. For example, in ASP.NET Core you can configure the dependency injection container like this:

```c#
services.AddSingleton<IHtmlSanitizer, HtmlSanitizer>();
```