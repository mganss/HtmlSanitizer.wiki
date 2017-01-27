# HtmlSanitizer.SanitizeUrl Method 
 

Sanitizes a URL.

**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
protected string SanitizeUrl(
	string url,
	string baseUrl
)
```


#### Parameters
&nbsp;<dl><dt>url</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URL.</dd><dt>baseUrl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The base URL relative URLs are resolved against (empty or null for no resolution).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The sanitized URL or null if no safe URL can be created.

## See Also


#### Reference
<a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer Class</a><br /><a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />