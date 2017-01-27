# HtmlSanitizer Constructor 
 

Initializes a new instance of the <a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer</a> class.

**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
public HtmlSanitizer(
	IEnumerable<string> allowedTags = null,
	IEnumerable<string> allowedSchemes = null,
	IEnumerable<string> allowedAttributes = null,
	IEnumerable<string> uriAttributes = null,
	IEnumerable<string> allowedCssProperties = null
)
```


#### Parameters
&nbsp;<dl><dt>allowedTags (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The allowed tag names such as "a" and "div". When `null`, uses <a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedTags">DefaultAllowedTags</a></dd><dt>allowedSchemes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The allowed HTTP schemes such as "http" and "https". When `null`, uses <a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedSchemes">DefaultAllowedSchemes</a></dd><dt>allowedAttributes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The allowed HTML attributes such as "href" and "alt". When `null`, uses <a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedAttributes">DefaultAllowedAttributes</a></dd><dt>uriAttributes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />the HTML attributes that can contain a URI such as "href". When `null`, uses <a href="F_Ganss_XSS_HtmlSanitizer_DefaultUriAttributes">DefaultUriAttributes</a></dd><dt>allowedCssProperties (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />the allowed CSS properties such as "font" and "margin". When `null`, uses <a href="F_Ganss_XSS_HtmlSanitizer_DefaultAllowedCssProperties">DefaultAllowedCssProperties</a></dd></dl>

## See Also


#### Reference
<a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer Class</a><br /><a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />