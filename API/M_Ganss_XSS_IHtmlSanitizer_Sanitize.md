# IHtmlSanitizer.Sanitize Method 
 

Sanitizes the specified HTML.

**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
string Sanitize(
	string html,
	string baseUrl = "",
	IMarkupFormatter outputFormatter = null
)
```


#### Parameters
&nbsp;<dl><dt>html</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The HTML to sanitize.</dd><dt>baseUrl (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The base URL relative URLs are resolved against. No resolution if empty.</dd><dt>outputFormatter (Optional)</dt><dd>Type: IMarkupFormatter<br />The formatter used to render the DOM. Using the default formatter if null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The sanitized HTML.

## See Also


#### Reference
<a href="T_Ganss_XSS_IHtmlSanitizer">IHtmlSanitizer Interface</a><br /><a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />