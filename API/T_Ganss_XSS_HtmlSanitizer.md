# HtmlSanitizer Class
 

Cleans HTML documents and fragments from constructs that can lead to <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">XSS attacks</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ganss.XSS.HtmlSanitizer<br />
**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
public class HtmlSanitizer : IHtmlSanitizer
```

The HtmlSanitizer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer__ctor">HtmlSanitizer</a></td><td>
Initializes a new instance of the HtmlSanitizer class.</td></tr></table>&nbsp;
<a href="#htmlsanitizer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowDataAttributes">AllowDataAttributes</a></td><td>
Allow all HTML5 data attributes; the attributes prefixed with data-</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedAtRules">AllowedAtRules</a></td><td>
Gets or sets the allowed CSS at-rules such as "@media" and "@font-face".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedAttributes">AllowedAttributes</a></td><td>
Gets or sets the allowed HTML attributes such as "href" and "alt".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedCssProperties">AllowedCssProperties</a></td><td>
Gets or sets the allowed CSS properties such as "font" and "margin".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedSchemes">AllowedSchemes</a></td><td>
Gets or sets the allowed HTTP schemes such as "http" and "https".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedTags">AllowedTags</a></td><td>
Gets or sets the allowed HTML tag names such as "a" and "div".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DefaultHtmlParserFactory">DefaultHtmlParserFactory</a></td><td>
Gets or sets the default <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> object that creates the parser used for parsing the input.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DefaultKeepChildNodes">DefaultKeepChildNodes</a></td><td>
Gets or sets the default value indicating whether to keep child nodes of elements that are removed. Default is false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DefaultOutputFormatter">DefaultOutputFormatter</a></td><td>
Gets or sets the default IMarkupFormatter object used for generating output. Default is <a href="F_Ganss_XSS_HtmlFormatter_Instance">Instance</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DisallowCssPropertyValue">DisallowCssPropertyValue</a></td><td>
Gets or sets a regex that must not match for legal CSS property values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_HtmlParserFactory">HtmlParserFactory</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> object the creates the parser used for parsing the input.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_KeepChildNodes">KeepChildNodes</a></td><td>
Gets or sets a value indicating whether to keep child nodes of elements that are removed. Default is <a href="P_Ganss_XSS_HtmlSanitizer_DefaultKeepChildNodes">DefaultKeepChildNodes</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_OutputFormatter">OutputFormatter</a></td><td>
Gets or sets the IMarkupFormatter object used for generating output. Default is <a href="P_Ganss_XSS_HtmlSanitizer_DefaultOutputFormatter">DefaultOutputFormatter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_UriAttributes">UriAttributes</a></td><td>
Gets or sets the HTML attributes that can contain a URI such as "href".</td></tr></table>&nbsp;
<a href="#htmlsanitizer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_DecodeCss">DecodeCss</a></td><td>
Decodes CSS unicode escapes and removes comments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_GetSafeUri">GetSafeUri</a></td><td>
Tries to create a safe <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> object from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_OnPostProcessNode">OnPostProcessNode</a></td><td>
Raises the [E:PostProcessNode] event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_OnRemovingAtRule">OnRemovingAtRule</a></td><td>
Raises the [E:RemovingAtRule] event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_OnRemovingAttribute">OnRemovingAttribute</a></td><td>
Raises the [E:RemovingAttribute] event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_OnRemovingComment">OnRemovingComment</a></td><td>
Raises the [E:RemovingComment] event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_OnRemovingStyle">OnRemovingStyle</a></td><td>
Raises the [E:RemovingStyle] event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_OnRemovingTag">OnRemovingTag</a></td><td>
Raises the [E:RemovingTag] event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_Sanitize">Sanitize</a></td><td>
Sanitizes the specified HTML body fragment. If a document is given, only the body part will be returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_SanitizeDocument">SanitizeDocument</a></td><td>
Sanitizes the specified HTML document. Even if only a fragment is given, a whole document will be returned.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_SanitizeStyle">SanitizeStyle</a></td><td>
Sanitizes the style.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ganss_XSS_HtmlSanitizer_SanitizeUrl">SanitizeUrl</a></td><td>
Sanitizes a URL.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#htmlsanitizer-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_HtmlSanitizer_PostProcessNode">PostProcessNode</a></td><td>
Occurs for every node after sanitizing.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_HtmlSanitizer_RemovingAtRule">RemovingAtRule</a></td><td>
Occurs before an at-rule is removed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_HtmlSanitizer_RemovingAttribute">RemovingAttribute</a></td><td>
Occurs before an attribute is removed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_HtmlSanitizer_RemovingComment">RemovingComment</a></td><td>
Occurs before a comment is removed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_HtmlSanitizer_RemovingStyle">RemovingStyle</a></td><td>
Occurs before a style is removed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_HtmlSanitizer_RemovingTag">RemovingTag</a></td><td>
Occurs before a tag is removed.</td></tr></table>&nbsp;
<a href="#htmlsanitizer-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedAtRules">DefaultAllowedAtRules</a></td><td>
The default allowed CSS at-rules.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedAttributes">DefaultAllowedAttributes</a></td><td>
The default allowed HTML attributes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedCssProperties">DefaultAllowedCssProperties</a></td><td>
The default allowed CSS properties.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedSchemes">DefaultAllowedSchemes</a></td><td>
The default allowed URI schemes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedTags">DefaultAllowedTags</a></td><td>
The default allowed HTML tag names.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultDisallowedCssPropertyValue">DefaultDisallowedCssPropertyValue</a></td><td>
The default regex for disallowed CSS property values.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ganss_XSS_HtmlSanitizer_DefaultUriAttributes">DefaultUriAttributes</a></td><td>
The default URI attributes.</td></tr></table>&nbsp;
<a href="#htmlsanitizer-class">Back to Top</a>

## Remarks
XSS attacks can occur at several levels within an HTML document or fragment:
&nbsp;<ul><li>HTML Tags (e.g. the <script> tag)</li><li>HTML attributes (e.g. the "onload" attribute)</li><li>CSS styles (url property values)</li><li>malformed HTML or HTML that exploits parser bugs in specific browsers</li></ul>&nbsp;
The HtmlSanitizer class addresses all of these possible attack vectors by using a sophisticated HTML parser (<a href="https://github.com/AngleSharp/AngleSharp">AngleSharp</a>).

In order to facilitate different use cases, HtmlSanitizer can be customized at the levels mentioned above:
&nbsp;<ul><li>You can specify the allowed HTML tags through the property <a href="P_Ganss_XSS_HtmlSanitizer_AllowedTags">AllowedTags</a>. All other tags will be stripped.</li><li>You can specify the allowed HTML attributes through the property <a href="P_Ganss_XSS_HtmlSanitizer_AllowedAttributes">AllowedAttributes</a>. All other attributes will be stripped.</li><li>You can specify the allowed CSS property names through the property <a href="P_Ganss_XSS_HtmlSanitizer_AllowedCssProperties">AllowedCssProperties</a>. All other styles will be stripped.</li><li>You can specify the allowed URI schemes through the property <a href="P_Ganss_XSS_HtmlSanitizer_AllowedCssProperties">AllowedCssProperties</a>. All other URIs will be stripped.</li><li>You can specify the HTML attributes that contain URIs (such as "src", "href" etc.) through the property <a href="P_Ganss_XSS_HtmlSanitizer_UriAttributes">UriAttributes</a>.</li></ul>

## Examples

```
var sanitizer = new HtmlSanitizer();
var html = @"<script>alert('xss')</script><div onload=""alert('xss')"" style=""background-color: test"">Test<img src=""test.gif"" style=""background-image: url(javascript:alert('xss')); margin: 10px""></div>";
var sanitized = sanitizer.Sanitize(html, "http://www.example.com");
// -> "<div style="background-color: test">Test<img style="margin: 10px" src="http://www.example.com/test.gif"></div>"
```


## See Also


#### Reference
<a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />