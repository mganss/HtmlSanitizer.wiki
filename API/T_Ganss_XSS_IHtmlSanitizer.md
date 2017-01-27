# IHtmlSanitizer Interface
 

Enables an inheriting class to implement an HtmlSanitizer class, which cleans HTML documents and fragments from constructs that can lead to <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">XSS attacks</a>.

**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
public interface IHtmlSanitizer
```

The IHtmlSanitizer type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_AllowDataAttributes">AllowDataAttributes</a></td><td>
Allow all HTML5 data attributes; the attributes prefixed with data-</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_AllowedAttributes">AllowedAttributes</a></td><td>
Gets or sets the allowed HTML attributes such as "href" and "alt".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_AllowedCssProperties">AllowedCssProperties</a></td><td>
Gets or sets the allowed CSS properties such as "font" and "margin".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_AllowedSchemes">AllowedSchemes</a></td><td>
Gets or sets the allowed HTTP schemes such as "http" and "https".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_AllowedTags">AllowedTags</a></td><td>
Gets or sets the allowed HTML tag names such as "a" and "div".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_DisallowCssPropertyValue">DisallowCssPropertyValue</a></td><td>
Gets or sets a regex that must not match for legal CSS property values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_IHtmlSanitizer_UriAttributes">UriAttributes</a></td><td>
Gets or sets the HTML attributes that can contain a URI such as "href".</td></tr></table>&nbsp;
<a href="#ihtmlsanitizer-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ganss_XSS_IHtmlSanitizer_Sanitize">Sanitize</a></td><td>
Sanitizes the specified HTML.</td></tr></table>&nbsp;
<a href="#ihtmlsanitizer-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_IHtmlSanitizer_PostProcessNode">PostProcessNode</a></td><td>
Occurs for every node after sanitizing.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_IHtmlSanitizer_RemovingAttribute">RemovingAttribute</a></td><td>
Occurs before an attribute is removed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_IHtmlSanitizer_RemovingStyle">RemovingStyle</a></td><td>
Occurs before a style is removed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ganss_XSS_IHtmlSanitizer_RemovingTag">RemovingTag</a></td><td>
Occurs before a tag is removed.</td></tr></table>&nbsp;
<a href="#ihtmlsanitizer-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />