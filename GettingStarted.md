## Getting Started

The simplest method of getting started is to add the [NuGet package](https://www.nuget.org/packages/HtmlSanitizer/) to your project:

```language-powershell
Install-Package HtmlSanitizer
```

If you cannot use NuGet directly in your project, you can also [clone and build the source](https://github.com/mganss/HtmlSanitizer), and then add a reference the **HtmlSanitizer** assembly.

Once you have a reference to the **HtmlSanitizer** assembly, using the library is fairly straightfoward.

### Usage

```C#
// Create an instance of HtmlSanitizer
var sanitizer = new HtmlSanitizer();

// This is an example of unsanitized text containing an XSS attack
var html = @"<script>alert('xss')</script><div onload=""alert('xss')"""
    + @"style=""background-color: test"">Test<img src=""test.gif"""
    + @"style=""background-image: url(javascript:alert('xss')); margin: 10px""></div>";

// Call the Sanitize method to clean the text above
var sanitized = sanitizer.Sanitize(html, "http://www.example.com");

// This is just a test to prove the text was cleaned properly. In real life, you would
// store, display, etc. the text as your requirements dictate.
Assert.That(sanitized, Is.EqualTo(@"<div style=""background-color: test"">"
    + @"Test<img style=""margin: 10px"" src=""http://www.example.com/test.gif""></div>"));
```

The `Sanitize` method has only one required parameter, `html`, which contains the markup to be sanitized. You may also supply a base URL (used for resolving relative links) and an `IMarkupFormatter` object for formatting the sanitized markup.

### Try It Yourself

There's an [online demo](http://xss.ganss.org/), and a [.NET Fiddle](https://dotnetfiddle.net/qqpiDh) you can experiment with.