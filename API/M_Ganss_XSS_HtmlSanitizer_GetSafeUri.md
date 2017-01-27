# HtmlSanitizer.GetSafeUri Method 
 

Tries to create a safe <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> object from a string.

**Namespace:**&nbsp;<a href="N_Ganss_XSS">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
protected Uri GetSafeUri(
	string url
)
```


#### Parameters
&nbsp;<dl><dt>url</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URL.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> object or null if no safe <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> can be created.

## See Also


#### Reference
<a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer Class</a><br /><a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />