# HtmlSanitizer.Sanitize Method 
 

Sanitizes the specified HTML body fragment. If a document is given, only the body part will be returned.

**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
public string Sanitize(
	string html,
	string baseUrl = "",
	IMarkupFormatter outputFormatter = null
)
```


#### Parameters
&nbsp;<dl><dt>html</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The HTML body fragment to sanitize.</dd><dt>baseUrl (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The base URL relative URLs are resolved against. No resolution if empty.</dd><dt>outputFormatter (Optional)</dt><dd>Type: IMarkupFormatter<br />The formatter used to render the DOM. Using the <a href="P_Ganss_XSS_HtmlSanitizer_OutputFormatter">OutputFormatter</a> if null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The sanitized HTML body fragment.

#### Implements
<a href="M_Ganss_XSS_IHtmlSanitizer_Sanitize">IHtmlSanitizer.Sanitize(String, String, IMarkupFormatter)</a><br />

## See Also


#### Reference
<a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer Class</a><br /><a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />